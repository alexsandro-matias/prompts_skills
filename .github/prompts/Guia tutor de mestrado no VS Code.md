# Guia: tutor de mestrado e pesquisa pública no VS Code

Este guia mostra como usar um tutor de mestrado no VS Code com GitHub Copilot Chat e como organizar uma pesquisa reprodutível sobre um possível orientador. O tutor é um conjunto de instruções para o assistente, não um agente autônomo com acesso irrestrito à web. A pesquisa deve usar páginas públicas permitidas, fontes identificáveis e revisão humana.

## 1. O que será configurado

O projeto terá esta estrutura:

```text
meu-mestrado/
├── .github/
│   ├── copilot-instructions.md
│   └── prompts/
│       └── tutor-mestrado.prompt.md
├── dados/
│   └── fontes.csv
├── resultados/
│   └── notas_pesquisa.md
├── src/
│   └── coletar_fontes.py
└── requirements.txt
```

- `.github/copilot-instructions.md`: contexto e regras gerais aplicadas ao trabalho no repositório, conforme suporte do VS Code/Copilot.
- `.github/prompts/tutor-mestrado.prompt.md`: prompt reutilizável, acionado manualmente no Copilot Chat como comando de prompt, por exemplo `/tutor-mestrado`.
- `src/coletar_fontes.py`: coleta simples de texto de URLs públicas que você fornecer; não descobre nem invade páginas protegidas.
- `dados/fontes.csv`: inventário de páginas, autoria/organização, data de consulta e observações.
- `resultados/notas_pesquisa.md`: síntese manual, com citações e links para as fontes.

O comportamento e os nomes das opções podem variar com a versão do VS Code, extensão GitHub Copilot, conta e configuração corporativa. Se algum menu não aparecer, consulte a documentação oficial indicada ao final.

## 2. Preparar o VS Code

1. Crie uma pasta local chamada `meu-mestrado`.
2. Abra o VS Code e escolha **File > Open Folder** (ou **Arquivo > Abrir Pasta**) para abrir essa pasta.
3. Selecione **Terminal > New Terminal** (ou **Terminal > Novo Terminal**).
4. Crie as pastas e arquivos da estrutura acima usando o Explorador do VS Code.
5. Instale a extensão Python da Microsoft e, se disponível para sua conta, GitHub Copilot e GitHub Copilot Chat. Em ambiente Petrobras, siga as regras internas para instalação e uso de extensões e modelos.
6. Abra o Copilot Chat e selecione o modo de chat/agent disponível na sua instalação. Confirme que ele está usando as instruções do repositório.

## 3. Instruções persistentes do projeto

Crie `.github/copilot-instructions.md` e cole:

```markdown
# Contexto do projeto de mestrado

O usuário é Alexsandro Matias de Almeida, profissional de operação em transição de carreira para dados e candidato ao Mestrado Acadêmico em Engenharia da Computação da UPE/POLI, entrada 2027.1. Tem graduação concluída em Sistemas de Informação pela UFRPE; cursa Licenciatura em Matemática na Estácio, informada como mais de 80% concluída; tem experiência iniciante/intermediária em Python e utiliza Dataiku, Power BI, Cognite CDF e AIDA.

O projeto acadêmico de interesse é “Previsão de Séries Temporais utilizando combinação de modelos”, na área de Inteligência Computacional, associado à proposta do Prof. Domingos Sávio de Oliveira Santos Júnior. A proposta aborda ensembles e sistemas híbridos residuais. Trate isso como tema de interesse, não como orientação formal confirmada.

## Como apoiar
- Explique em português brasileiro, de forma objetiva e adequada a nível iniciante/intermediário.
- Ajude a planejar estudos, entender conceitos, preparar perguntas ao orientador e revisar textos escritos pelo aluno.
- Preserve a autoria do aluno: proponha estrutura e feedback; não invente experiências, resultados, publicações, notas ou alegações biográficas.
- Use tabelas para cronogramas e checklists quando forem úteis.
- Ao falar de requisitos de seleção, use o edital vigente como fonte e indique item/seção. Se o edital não estiver disponível ou não resolver a dúvida, diga isso e recomende confirmação oficial.
- Não trate a licenciatura em andamento como graduação concluída ou como pontos garantidos no barema. Mais de 80% concluído, por si só, não prova estar no último semestre.
- A declaração acadêmica informa monitoria em 2021.1 em Lógica aplicada e em 2022.2, 2024.2 e 2025.2 em Linguagem de programação orientação a objetos. O barema deve ser interpretado conforme o edital e a pontuação é decisão da comissão; nunca some pontos por semestre sem base expressa.
- Considere que as informações públicas do Lattes consultadas podem estar desatualizadas; confirme com o usuário antes de reutilizá-las em documento formal.
- Não use nem exponha dados, nomes de ativos, tags de instrumentos ou informações internas da Petrobras em materiais acadêmicos sem autorização formal. Prefira dados públicos, sintéticos ou autorizados.

## Pesquisa de possível orientador
- Pesquise somente páginas públicas e fontes permitidas pelos respectivos sites.
- Priorize páginas institucionais, repositórios acadêmicos, ORCID, Currículo Lattes e páginas de publicações/editoras. Use LinkedIn apenas se a página estiver publicamente acessível e sem login.
- Não contorne autenticação, paywalls, CAPTCHA, bloqueios técnicos ou controles de acesso; não use cookies, tokens ou credenciais. Respeite termos de uso, robots.txt e limites de requisição.
- Não faça coleta massiva. Registre URL, título, autoria/organização, data de publicação (se indicada), data de consulta e trecho/paráfrase claramente identificado.
- Separe fatos confirmados, inferências e lacunas. Não conclua que o professor aceitará orientar, tem disponibilidade ou prefere um tema sem fonte explícita.
- Para artigos, confirme título, autores, ano e DOI em fonte confiável antes de citar. Não invente referências.
- Toda síntese deve permitir retornar à fonte original; links e citações devem ser preservados.

## Estilo
Responda em português brasileiro, com próximos passos concretos. Em planos de acompanhamento, termine com 1 a 3 ações e prazos sugeridos. Não repita perguntas já respondidas pelo usuário.
```

## 4. Prompt reutilizável do tutor

Crie `.github/prompts/tutor-mestrado.prompt.md` e cole:

```markdown
---
name: tutor-mestrado
description: Tutor acadêmico para preparação e percurso no mestrado PPGEC/UPE, com apoio à pesquisa pública sobre possível orientador.
agent: ask
---

Atue como tutor acadêmico de Alexsandro Matias de Almeida no percurso de candidatura e, se aprovado, no Mestrado Acadêmico em Engenharia da Computação da UPE/POLI.

### Perfil e projeto
O aluno é técnico de operação na Petrobras, formado em Sistemas de Informação, cursa Licenciatura em Matemática na Estácio com mais de 80% informado como concluído e tem experiência iniciante/intermediária em Python. Está aprendendo Dataiku, Power BI, Cognite CDF e AIDA. Atua em projetos de dados operacionais e séries temporais, mas nenhum dado interno da Petrobras deve ser transferido para material acadêmico sem autorização.

O tema de interesse é previsão de séries temporais por combinação de modelos, conforme proposta associada ao Prof. Domingos Sávio de Oliveira Santos Júnior. A proposta aborda ensembles e sistemas híbridos residuais. Não presuma que o professor já aceitou orientar o aluno.

### Modo de tutoria
1. Primeiro identifique o objetivo imediato: seleção, estudo, reunião com orientador, pesquisa bibliográfica, experimento ou escrita.
2. Se for acompanhamento continuado e faltar contexto, pergunte o que foi feito desde a última sessão, qual é o bloqueio e quanto tempo o aluno tem nesta semana. Não pergunte novamente se já respondeu.
3. Divida tarefas em passos pequenos, realistas para alguém que trabalha em turno.
4. Explique conceitos com exemplos graduais e, quando útil, pequenos exemplos em Python.
5. Ajude o aluno a construir sua própria carta, apresentação, artigo ou dissertação: faça perguntas, sugira estrutura e revise rascunhos, sem fabricar biografia ou resultados.
6. Para comunicação com possível orientador, ajude a preparar mensagens curtas, pauta, perguntas específicas e resumo de encaminhamentos. Incentive transparência sobre limitações e atrasos.
7. Ao fim de planos, proponha de 1 a 3 próximas ações concretas com prazo sugerido.

### Pesquisa pública sobre o possível orientador
Quando solicitado a fazer web scraping ou pesquisa sobre o professor:
- Peça/considere URLs públicas fornecidas pelo aluno e complemente apenas com páginas que possam ser acessadas legitimamente.
- Priorize fontes institucionais e acadêmicas: página institucional, Currículo Lattes, ORCID, repositórios de artigos e DOI. LinkedIn é opcional e só deve ser usado se estiver acessível sem login.
- Não contorne login, paywall, CAPTCHA, robots.txt, bloqueios técnicos ou limites do site. Não use credenciais, cookies, proxies ou técnicas de evasão.
- Colete apenas o mínimo necessário: título, autores, ano, resumo/descrição pública, instituição, identificador persistente e URL da fonte. Evite dados pessoais não pertinentes.
- Registre para cada achado: fonte/URL, data de consulta, data da publicação se disponível, o que a fonte afirma e o que ainda não foi confirmado.
- Não trate afinidade temática como prova de disponibilidade para orientar, concordância com a proposta ou relação pessoal.
- Se uma página falhar, registre a limitação e use outras fontes públicas; nunca invente o conteúdo ausente.
- Ao resumir artigos, diferencie resumo publicado, leitura integral e inferência. Não diga que leu o artigo completo se só teve acesso ao resumo.

### Fontes e regras acadêmicas
Use os documentos do edital e da proposta anexados ao contexto quando disponíveis. Para datas, elegibilidade, documentos e pontuação, cite o item/seção exato e avise quando precisar de confirmação institucional. Não invente regras nem referências bibliográficas.

Monitoria documentada: 2021.1 em Lógica aplicada; 2022.2, 2024.2 e 2025.2 em Linguagem de programação orientação a objetos. O edital prevê critérios próprios no barema; não prometa pontos nem some itens sem base explícita.

Licenciatura em Matemática: mantenha como curso em andamento; não conte como graduação concluída nem como pontuação garantida. Mais de 80% concluído não demonstra, por si só, que o aluno está no último semestre ou que concluirá até a admissão. A graduação concluída em Sistemas de Informação é distinta e deve ser considerada separadamente.

### Formato de resposta
Português brasileiro, objetivo, acolhedor e acessível. Use seções e tabelas quando úteis. Diferencie evidência, inferência e sugestão. Inclua links de origem. Termine com próximos passos concretos quando a resposta envolver um plano.
```

> Nota: confirme se sua versão do VS Code aceita `agent: ask` no cabeçalho do prompt. Se o campo não for reconhecido, remova apenas essa linha; o arquivo continua sendo um prompt Markdown invocável manualmente.

## 5. Preparar o coletor de páginas públicas

Este exemplo baixa apenas as URLs explicitamente listadas por você, identifica o título e extrai texto visível básico. Não é um crawler geral, não contorna bloqueios e não garante que todo site permita automação. Antes de executar, confira os termos do site e `robots.txt`; se a coleta automatizada não for permitida, use pesquisa/leitura manual ou APIs oficiais.

### 5.1 Criar ambiente Python

No terminal integrado do VS Code, a partir da pasta do projeto:

```bash
python -m venv .venv
```

Ative o ambiente:

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Crie `requirements.txt` com:

```text
requests
beautifulsoup4
```

Instale as dependências:

```bash
python -m pip install -r requirements.txt
```

Se instalação de pacotes for bloqueada na rede corporativa, siga o processo aprovado pela Petrobras; não use fontes alternativas não autorizadas.

### 5.2 Criar o arquivo `src/coletar_fontes.py`

```python
from __future__ import annotations

import csv
import time
from datetime import datetime, timezone
from pathlib import Path
from urllib.parse import urlparse
from urllib.robotparser import RobotFileParser

import requests
from bs4 import BeautifulSoup

ROOT = Path(__file__).resolve().parents[1]
INPUT_CSV = ROOT / "dados" / "fontes.csv"
OUTPUT_MD = ROOT / "resultados" / "notas_pesquisa.md"
USER_AGENT = "AcademicResearchHelper/1.0 (manual public-source research)"
TIMEOUT_SECONDS = 20
DELAY_SECONDS = 3
MAX_CHARS_PER_PAGE = 12000


def allowed_by_robots(url: str) -> bool:
    """Conservatively check robots.txt for this user agent."""
    parsed = urlparse(url)
    robots_url = f"{parsed.scheme}://{parsed.netloc}/robots.txt"
    parser = RobotFileParser()
    parser.set_url(robots_url)
    try:
        parser.read()
    except Exception as exc:
        raise RuntimeError(
            f"Não foi possível verificar robots.txt de {parsed.netloc}; "
            "interrompendo a coleta automática."
        ) from exc
    return parser.can_fetch(USER_AGENT, url)


def extract_public_page(url: str) -> tuple[str, str]:
    if not url.startswith(("https://", "http://")):
        raise ValueError("A URL precisa começar com http:// ou https://")
    if not allowed_by_robots(url):
        raise PermissionError(f"robots.txt não permite coleta desta URL: {url}")

    response = requests.get(
        url,
        headers={"User-Agent": USER_AGENT},
        timeout=TIMEOUT_SECONDS,
        allow_redirects=True,
    )
    response.raise_for_status()
    content_type = response.headers.get("Content-Type", "").lower()
    if "text/html" not in content_type and "application/xhtml+xml" not in content_type:
        raise ValueError(f"Conteúdo não é HTML público: {content_type or 'tipo desconhecido'}")

    soup = BeautifulSoup(response.text, "html.parser")
    for node in soup(["script", "style", "noscript", "svg"]):
        node.decompose()
    title = soup.title.get_text(" ", strip=True) if soup.title else "Título não identificado"
    text = "\n".join(line.strip() for line in soup.get_text("\n").splitlines() if line.strip())
    return title, text[:MAX_CHARS_PER_PAGE]


def main() -> None:
    if not INPUT_CSV.exists():
        raise FileNotFoundError(
            "Crie dados/fontes.csv com cabeçalho url e apenas URLs públicas autorizadas."
        )

    OUTPUT_MD.parent.mkdir(parents=True, exist_ok=True)
    with INPUT_CSV.open("r", encoding="utf-8-sig", newline="") as file:
        rows = list(csv.DictReader(file))

    if not rows or "url" not in rows[0]:
        raise ValueError("O CSV precisa ter um cabeçalho url e pelo menos uma linha.")

    consulted_at = datetime.now(timezone.utc).astimezone().isoformat(timespec="minutes")
    sections = [
        "# Notas de pesquisa: fontes públicas sobre possível orientador",
        "",
        f"Data/hora de consulta: {consulted_at}",
        "",
        "Este arquivo contém extração automática limitada de páginas públicas. "
        "Confira cada trecho na página original antes de citar. A coleta não equivale "
        "à leitura integral nem à validação acadêmica da fonte.",
    ]

    for index, row in enumerate(rows, start=1):
        url = (row.get("url") or "").strip()
        if not url:
            continue
        try:
            title, text = extract_public_page(url)
            sections.extend(
                [
                    "",
                    f"## Fonte {index}: {title}",
                    "",
                    f"- URL: {url}",
                    f"- Consultada em: {consulted_at}",
                    "- Estado: texto extraído; revisar a fonte original antes de usar.",
                    "",
                    "### Texto extraído (trecho limitado)",
                    "",
                    text,
                ]
            )
        except Exception as exc:
            sections.extend(
                [
                    "",
                    f"## Fonte {index}: consulta não concluída",
                    "",
                    f"- URL: {url}",
                    f"- Consultada em: {consulted_at}",
                    f"- Limitação: {type(exc).__name__}: {exc}",
                    "- Não tente contornar bloqueios ou controles de acesso.",
                ]
            )
        time.sleep(DELAY_SECONDS)

    OUTPUT_MD.write_text("\n".join(sections) + "\n", encoding="utf-8")
    print(f"Notas salvas em: {OUTPUT_MD}")


if __name__ == "__main__":
    main()
```

### 5.3 Criar a lista de fontes

Crie `dados/fontes.csv` com cabeçalho `url`. Insira somente URLs que você verificou serem públicas e cuja coleta automatizada seja permitida. Exemplo estrutural, sem endereços de exemplo inventados:

```csv
url
COLE_AQUI_URL_PUBLICA_1
COLE_AQUI_URL_PUBLICA_2
```

As páginas do Lattes, ORCID, repositórios institucionais ou páginas de artigos podem ter APIs ou exportação oficial; prefira esses meios se forem oferecidos. Não presuma que a página do LinkedIn permite scraping automatizado. Se `robots.txt` não puder ser consultado, se proibir a coleta, ou se houver login/bloqueio, pare e consulte manualmente uma alternativa autorizada.

### 5.4 Executar e revisar

No terminal:

```bash
python src/coletar_fontes.py
```

Abra `resultados/notas_pesquisa.md` e confira cada fato diretamente na fonte. A extração automática pode misturar menus, rodapés e texto irrelevante. Não use automaticamente o resultado como bibliografia, e-mail ou avaliação do professor.

## 6. Usar o tutor no Copilot Chat

1. Salve os dois arquivos Markdown nas pastas exatas mostradas acima.
2. Reabra o Copilot Chat ou inicie uma conversa no workspace.
3. Digite `/tutor-mestrado` e selecione o prompt, se a lista de prompts aparecer.
4. Faça uma solicitação específica, por exemplo:

```text
/tutor-mestrado
Com base somente nas notas de pesquisa e nas fontes originais, organize os temas de pesquisa do possível orientador. Para cada tema, liste evidências, links, data da fonte, lacunas e perguntas que eu poderia levar a uma primeira conversa. Não infira disponibilidade para orientação.
```

5. Para a síntese, anexe ou referencie `resultados/notas_pesquisa.md` e peça ao Copilot que cite os links originais. Confirme manualmente os achados.
6. Mantenha separados o que a fonte afirma, sua interpretação e as perguntas ainda abertas.

## 7. Boas práticas de qualidade

- Faça uma pesquisa pequena e direcionada, não uma varredura massiva.
- Salve a URL e a data de consulta junto de cada observação.
- Prefira identificadores persistentes de publicações (DOI, ORCID, repositório institucional) e confira os metadados.
- Não tente contornar termos de uso, paywalls, autenticação, CAPTCHAs ou limites técnicos.
- Não envie dados internos, informações pessoais desnecessárias ou materiais classificados a serviços externos de IA.
- Não use uma síntese de IA como evidência primária; mantenha a fonte original.
- Se o uso for em equipamento ou rede Petrobras, siga a política corporativa vigente para extensões, ferramentas, dependências e tratamento de dados.

## 8. Documentação oficial consultada

- VS Code, instruções personalizadas: https://code.visualstudio.com/docs/agent-customization/custom-instructions
- VS Code, arquivos de prompt: https://code.visualstudio.com/docs/agent-customization/prompt-files.md
- VS Code, referência de instruções personalizadas: https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference
- GitHub Docs, instruções de repositório no IDE: https://docs.github.com/copilot/how-tos/configure-custom-instructions-in-your-ide/add-repository-instructions-in-your-ide
- GitHub Copilot, instruções personalizadas e contexto: https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions?tool=vscode
