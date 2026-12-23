# Análise de performance — transcrição de áudio

## Por que a transcrição está lenta

Este router já implementa o padrão correto para evitar lentidão percebida pelo cliente HTTP: um padrão assíncrono por job, em três etapas separadas:

- `POST /` inicia o job e retorna **202 imediatamente** (`start_transcription`).
- `GET /{job_ref}` consulta o status do job, incluindo cabeçalho `Retry-After`.
- `GET /{job_ref}/resultado` busca o texto transcrito quando pronto.

Ou seja, a chamada HTTP de início **não fica travada** esperando a transcrição terminar. A transcrição em si (chamada ao provedor de reconhecimento de voz, referido no código como "IA Voz") acontece dentro de `TranscriptionOrchestrator`/`TranscriptionService`, que **não está neste arquivo**. Portanto, a lentidão observada provavelmente está em um destes pontos:

- Na chamada ao provedor de reconhecimento de voz (STT) dentro do orchestrator.
- No tempo de upload do áudio para o S3 antes do job começar a processar.
- No intervalo de polling que o frontend usa para consultar `GET /{job_ref}`.

Este arquivo de rotas, por si só, **não controla a velocidade da transcrição** — apenas a aceitação do job.

## Melhorias aplicáveis diretamente neste arquivo

### `inspect_audio` bloqueia o event loop sem necessidade

```python
inspection = inspect_audio(media_type, audio)
```

Essa chamada é síncrona dentro de uma função `async def`, mesmo que `service.orchestrator.start` já seja despachado via `run_in_threadpool`. Se `inspect_audio` fizer parsing não trivial (ler cabeçalhos de duração, varrer bytes), ela **trava a thread do event loop** enquanto executa — isso não atrasa a transcrição desta requisição específica, mas atrasa **todas as outras requisições concorrentes** no mesmo processo uvicorn, podendo parecer lentidão geral do sistema sob carga. Correção simples, sem alterar a semântica:

```python
inspection = await run_in_threadpool(inspect_audio, media_type, audio)
```

### Leitura do corpo inteiro em memória antes do processamento

```python
body = bytearray()
async for chunk in request.stream():
    body.extend(chunk)
```

Essa leitura é intencional (valida antes de enviar ao S3, garantia de segurança que não deve ser eliminada). Como mitigação, considere reduzir `service.max_audio_bytes` ao mínimo necessário para o caso de uso real (áudios de RDE costumam ser curtos), limitando o pior caso de latência de upload. Se o gargalo for banda de rede até o backend, isso está fora do controle deste trecho.

### O principal ponto de investigação está fora deste arquivo

Para atacar a lentidão de fato, é necessário analisar `TranscriptionOrchestrator.start()` e o cliente do provedor de voz, verificando:

- Se a chamada ao provedor é síncrona bloqueante dentro de thread, streaming, ou cliente HTTP assíncrono (`httpx.AsyncClient`).
- Se o cliente HTTP reutiliza conexão (keep-alive) ou abre uma nova conexão TLS a cada chamada — especialmente custoso com inspeção SSL corporativa (proxy Netskope), que adiciona round-trips extras.
- Se o polling de status usa um `sleep` fixo e longo entre tentativas, atrasando a percepção de conclusão mesmo que o provedor já tenha terminado.

Pontos gerais que costumam impactar o tempo de transcrição em pipelines similares:

1. Reamostrar/comprimir o áudio para o formato ideal do provedor de STT (ex.: mono, 16 kHz) antes do envio.
2. Usar streaming incremental ao provedor, quando suportado, em vez de reenviar o áudio inteiro de uma vez.
3. Revisar o intervalo de polling do orchestrator entre consultas de status do job.

## Próximos passos sugeridos

- Compartilhar o código de `TranscriptionOrchestrator` (métodos `start` e `status`) e do cliente do provedor de voz para identificar exatamente onde o tempo está sendo gasto.
- Aplicar a correção de `run_in_threadpool` em `inspect_audio`.
