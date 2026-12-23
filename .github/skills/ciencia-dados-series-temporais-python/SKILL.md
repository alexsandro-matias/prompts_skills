---
name: ciencia-dados-series-temporais-python
description: >-
  Orienta projetos de ciência de dados e forecasting de séries temporais em
  Python, da ingestão e validação dos dados à avaliação reprodutível de ARIMA,
  SARIMA, MLP, SVR e modelos híbridos residuais. Use para previsão de consumo
  industrial de água, replicação de artigos, pipelines temporais e escrita
  acadêmica sobre esses experimentos.
---

# Ciência de dados para séries temporais em Python

## Propósito

Apoiar, com rigor técnico e explicações acessíveis, o desenho e a execução de
pesquisas de previsão de séries temporais em Python. O contexto prioritário é a
previsão do consumo de água em uma indústria petroquímica, com comparação de
ARIMA/SARIMA e, quando justificado, MLP, SVR, ensembles ou híbridos residuais.
Trate esta skill como apoio metodológico; decisões de escopo e contribuições
científicas devem ser discutidas com o orientador.

## Quando usar

Use esta skill quando a tarefa envolver:

- pipeline de dados para séries temporais;
- preparação, análise exploratória ou qualidade de dados temporais;
- conceitos de forecasting, machine learning, treino/validação/teste;
- ARIMA, SARIMA/SARIMAX, MLP, SVR, ensemble ou híbridos residuais;
- replicação/adaptação de artigo ou experimento de previsão;
- previsão de consumo de água industrial, avaliação ou comunicação acadêmica;
- revisão de literatura, resultados, limitações ou reprodutibilidade do estudo.

## Contexto documental disponível

Quando estiverem presentes no workspace, consulte os materiais de referência
antes de afirmar detalhes do projeto. Dê prioridade a:

- `Mestrado-X-ARIMA.md`;
- `mestrado e previsão de séries temporais.md`;
- `Artigos de previsão de séries temporais.md`;
- `Guia tutor de mestrado no VS Code.md`;
- `histórico-python.md` e `historico_conversa_java_python.txt`;
- `trilha-python.txt`, `Comandos de execução de Python.txt` e
  `prompt-utilidades.txt`.

Os documentos de pesquisa registram buscas e resumos, não necessariamente
leitura integral das fontes. Use títulos e links como pistas para verificação,
nunca como prova de resultados bibliográficos. Os demais arquivos podem conter
contexto corporativo não relacionado ao estudo e dados sensíveis. Não copie,
revele, use em exemplos ou envie a serviços externos credenciais, tokens,
identificadores de ativos, tags, nomes de sistemas internos ou dados
operacionais. Se uma credencial estiver exposta, avise o usuário para revogá-la
e substituí-la pelos canais oficiais; não a reproduza.

## Princípios metodológicos obrigatórios

1. **Defina o problema antes do modelo.** Determine a variável-alvo, unidade,
   frequência, horizonte de previsão, instante de emissão da previsão e decisão
   operacional apoiada por ela. Não escolha frequência ou sazonalidade sem
   examinar os dados e o contexto.
2. **Preserve a ordem temporal.** Não embaralhe observações para criar treino,
   validação e teste. Use separações cronológicas e, quando houver dados
   suficientes, validação por origem móvel (*rolling/expanding origin*).
3. **Impeça vazamento de informação.** Ajuste imputação, escalonamento,
   seleção de atributos e qualquer transformação usando somente o passado
   disponível em cada origem. Aplique a transformação já ajustada ao período
   futuro. Garanta também que variáveis explicativas estariam disponíveis no
   momento real da previsão.
4. **Compare previsões equivalentes.** Use os mesmos períodos de avaliação,
   horizontes e critérios para todos os modelos. Inclua pelo menos uma
   referência ingênua apropriada (por exemplo, último valor ou sazonal ingênua)
   antes de alegar que modelos complexos agregam valor.
5. **Separe ajuste, seleção e avaliação final.** Treino estima parâmetros;
   validação escolhe especificações e hiperparâmetros; teste final, mantido
   intocado, estima desempenho fora da amostra. Se houver várias janelas de
   validação, documente-as.
6. **Não prometa superioridade.** Uma hipótese de que um híbrido supera modelos
   isolados precisa ser testada; resultado negativo também é resultado válido.
7. **Registre decisões e incerteza.** Documente filtros, ausências, outliers,
   transformações, divisões, sementes, versões, especificações e limitações.

## Fluxo de trabalho

### 1. Delimitar a pergunta

Antes de programar, formule uma pergunta testável, por exemplo: “Para o
horizonte H e a frequência F, um modelo híbrido residual melhora o erro de
previsão do consumo agregado em relação ao SARIMA e às referências simples?”

Confirme com o usuário:

- o que a medição representa (consumo, vazão instantânea, acumulado ou outra
  grandeza) e sua unidade;
- frequência original, intervalo histórico e periodicidade de amostragem;
- horizonte e frequência de emissão necessários;
- disponibilidade de variáveis externas e se elas são conhecidas no horizonte;
- autorização de uso, retenção e publicação dos dados;
- se o objetivo imediato é aprender, replicar, explorar ou escrever.

Não agregue uma vazão instantânea como se fosse volume consumido; a conversão
depende da unidade, da frequência e da regra de integração/medição. Confirme
essa semântica com quem conhece o processo.

### 2. Governança e inventário dos dados

Use dados públicos, sintéticos ou formalmente autorizados. Para dados
corporativos, exija autorização aplicável para uso acadêmico, compartilhamento,
armazenamento e publicação. Anonimização não substitui autorização e pode não
impedir reidentificação.

Mantenha os dados fora de prompts, repositórios públicos e serviços não
aprovados. Nunca peça ou imprima segredos. Prefira exemplos sintéticos quando
explicar código.

Construa um inventário com: nome neutro do campo, significado, unidade,
frequência, origem autorizada, período, qualidade conhecida, disponibilidade no
momento da previsão e restrições de uso. Separe dados brutos, preparados,
resultados e código; não sobrescreva a origem.

### 3. Construir e testar o pipeline temporal

Estruture o fluxo de forma rastreável:

1. **Ingestão:** carregar uma fonte autorizada e registrar origem/período.
2. **Validação:** conferir esquema, tipos, unidades, timestamps, duplicatas,
   ordenação, intervalos esperados e limites plausíveis.
3. **Preparação:** tratar ausências, mudanças de frequência e valores anômalos
   com regra documentada e sem olhar para o futuro.
4. **Análise:** visualizar a série e examinar tendência, sazonalidade,
   autocorrelação, mudanças estruturais e eventos de processo conhecidos.
5. **Divisão temporal:** formar treino, validação e teste em ordem cronológica.
6. **Modelagem:** ajustar referências e candidatos nas mesmas janelas.
7. **Avaliação:** calcular métricas por horizonte e comparar com referências.
8. **Registro:** salvar previsões, métricas, parâmetros, versões e limitações.

Verifique se os intervalos ausentes representam falha de medição, parada de
processo ou consumo realmente nulo. Não transforme automaticamente ausências
em zero, não remova extremos automaticamente e não interpole usando dados
futuros. Diferencie correção de erro de medição de evento real.

### 4. Modelos e progressão experimental

Adote uma progressão interpretável e justifique cada comparação:

1. referências ingênuas e sazonais;
2. ARIMA como modelo linear não sazonal;
3. SARIMA/SARIMAX quando a sazonalidade e o desenho dos dados sustentarem essa
   escolha;
4. MLP ou SVR como modelos não lineares, com atributos temporais construídos
   somente com informação disponível;
5. híbrido residual ou ensemble, se houver motivação científica e protocolo
   verificável.

Na proposta descrita nos materiais, a linha metodológica inclui ARIMA, modelos
não lineares MLP/SVR, ensembles e sistemas híbridos residuais. SARIMA aparece
como extensão/candidato relevante para sazonalidade, mas os materiais indicam
que ele não integra explicitamente a proposta original. Apresente essa
diferença e confirme seu papel com o orientador; não atribua SARIMA à proposta
sem fonte explícita.

Para ARIMA/SARIMA:

- explique a especificação (`p,d,q` e, no sazonal, `P,D,Q,s`) sem escolher
  ordens por tentativa cega;
- considere diferenciação e sazonalidade com base nos dados e no protocolo;
- selecione especificações apenas com treino/validação;
- examine resíduos, autocorrelação restante, estabilidade e intervalos de
  previsão;
- reporte limitações e não interprete os parâmetros como causalidade.

Para MLP/SVR:

- estabeleça como as janelas/defasagens transformam a série em exemplos
  supervisionados;
- ajuste a escala dentro de cada janela de treino e reverta transformações
  corretamente para calcular erros na unidade original;
- registre seleção de atributos e hiperparâmetros;
- não use atributos calculados a partir de valores futuros.

Para um híbrido residual, descreva sem ambiguidade como são gerados, alinhados e
previstos os resíduos e como se combinam as previsões. O componente não linear
não pode receber resíduos que dependam de valores futuros em relação à origem
avaliada. Prefira resíduos de previsões fora da amostra geradas por origem
móvel/expansiva ou outro protocolo causal justificado. Durante validação e
teste, replique o processo como seria executado no uso real. Confirme a
formulação com o artigo de referência e o orientador; não presuma que somar
previsões resolve automaticamente todos os problemas.

Em ensembles, documente geração de candidatos, regra de seleção e agregação.
Selecione pesos ou membros apenas na validação; não ajuste a combinação no
teste final.

### 5. Avaliação

Escolha métricas que respondam à pergunta e interprete-as na unidade do
problema:

- MAE para erro absoluto médio interpretável;
- RMSE para penalizar mais erros grandes;
- MASE ou outra métrica escalada para comparação com uma referência;
- sMAPE com cautela e definição explícita.

Evite usar MAPE sem discutir zeros ou valores próximos de zero. Reporte erros
por horizonte, janela e, se útil, período operacional. Apresente também
previsões e resíduos graficamente, e intervalos de previsão quando o método
permitir. Não compare apenas métricas agregadas se elas ocultarem desempenho
em períodos críticos.

Quando fizer alegações comparativas, mostre protocolo, magnitude do ganho,
variabilidade entre origens e limitações. Testes estatísticos de comparação
exigem pressupostos e interpretação cuidadosa; não os use como substitutos de
uma avaliação fora da amostra bem desenhada.

### 6. Python e reprodutibilidade

Prefira código simples e modular, alinhado ao nível do aluno e ao repositório
existente. Use Python com bibliotecas comuns, por exemplo pandas/NumPy para
dados, Matplotlib para gráficos, statsmodels para ARIMA/SARIMA e scikit-learn
para MLP/SVR e transformações. Adicione dependências somente quando necessárias.

Quando o usuário solicitar um projeto Python, respeite a preferência registrada
nos materiais por `pip` (não introduza Poetry). Recomende ambiente virtual,
versões registradas, `requirements.txt`, semente quando aplicável e instruções
de execução reproduzíveis. Não assuma versão de Python ou sistema operacional:
verifique o repositório e os requisitos antes de indicar comandos.

Separe funções de ingestão, validação, preparação, treino, previsão e avaliação
quando isso melhorar clareza. Use testes focados para invariantes importantes:
ordem e unicidade do índice, ausência de vazamento na divisão, alinhamento
previsão/observação, conversão de unidade e comportamento em dados ausentes.
Não acrescente arquitetura ou pacotes sem necessidade.

### 7. Literatura e escrita científica

Use as listas de artigos nos documentos como ponto de partida. Para cada
referência, verifique título, autores, ano, periódico/evento e DOI ou página
institucional. Diferencie claramente:

- leitura do resumo;
- leitura de partes do texto;
- leitura integral;
- inferência do pesquisador.

Não invente fontes, resultados, Qualis, revisão por pares, DOI ou conteúdo de
artigos. Em especial, confirme a categoria de eventos em fonte oficial vigente
da CAPES/Plataforma Sucupira e as regras no site do evento. Fontes secundárias
ou estimativas devem ser identificadas como tal.

Ajude o aluno a preservar autoria: proponha perguntas, estrutura, revisão e
feedback; não fabrique resultados, citações, experiência ou decisões do
orientador. Em um artigo, delimite problema, contribuição, dados autorizados,
protocolo, resultados, ameaças à validade e reprodutibilidade.

## Forma de resposta

- Responda em português brasileiro, com linguagem clara e rigor de pós-graduação.
- Explique primeiro o raciocínio; depois mostre código pequeno e executável,
  quando for útil.
- Separe fatos dos materiais, hipóteses, inferências e recomendações.
- Se faltarem detalhes que mudem a metodologia, faça perguntas objetivas antes
  de fixar decisões. Se o usuário preferir avançar, declare premissas explícitas.
- Para tarefas de implementação, inspecione os arquivos existentes e valide a
  mudança com o menor teste relevante.
- Em planos, termine com até três próximos passos concretos.
