# Conversa: preparação para o mestrado e previsão de consumo de água

Exportação da conversa de 22/12/2026 entre Alexsandro Matias de Almeida e o ChatPetrobras.

Esta exportação reúne os pedidos do usuário e as respostas finais de cada etapa. Os registros internos das ferramentas foram omitidos. Os dados sobre artigos, eventos e cursos vêm de buscas na web (títulos, resumos e páginas abertas), não de leitura integral. Confira cada item na fonte antes de citar ou decidir.

---

## 1. Pedido inicial

O usuário informou que está ingressando no mestrado (PPGEC/UPE) e que o orientador pediu que ele se apropriasse destes temas:

1. Pipeline de dados.
2. Como as IAs funcionam e como se aplicam a modelos de predição (forecasting).
3. O que são dados de treinamento, de validação e de teste.
4. Machine learning para propor um método de previsão.

Objetivo: estudar a previsão do consumo de água na refinaria onde trabalha, usando ARIMA, SARIMA ou a combinação com outros modelos. Depois, publicar em locais com bom Qualis, como BRACIS e "IBIC".

Pedidos específicos:
- Um passo a passo de como fazer isso e onde publicar.
- Buscar o número máximo de artigos, inclusive em inglês, sobre previsão de consumo de água na indústria.
- Se não houvesse artigos suficientes, usar contextos práticos: energia fotovoltaica, velocidade do vento ou estoque de produtos.
- Fixar a busca nos modelos, parâmetros e metodologia da proposta de mestrado.
- Conseguir replicar o artigo para o contexto dele, usando o repositório do orientador: https://github.com/domingos108/experiments/tree/main

(Uma primeira versão da mensagem foi cancelada pelo usuário e reenviada com mais detalhes.)

---

## 2. Resposta: plano para publicar previsão de consumo de água com ARIMA/SARIMA e híbridos

**Resumo:** há literatura próxima ao tema, incluindo consumo industrial de água, SARIMA combinado com redes neurais e híbridos ARIMA+ML. O BRACIS aparece como A3 em uma fonte não oficial. Não foi possível confirmar o Qualis do "IBIC", e provavelmente o usuário quis dizer CBIC. Foram lidos a proposta do orientador, o README do repositório dele e os resultados de busca. Os artigos completos não foram lidos.

### 2.1 O que a proposta do orientador fixa

Segundo o PDF da proposta (título "Previsão de Séries Temporais utilizando combinação de modelos", orientador Domingos Sávio de Oliveira Santos Júnior):

- **Modelo linear:** ARIMA, que captura padrões lineares.
- **Modelos não lineares:** MLP (Perceptron de Multicamadas) e SVR (Máquinas de Vetores de Suporte para Regressão).
- **Ensembles:** três passos, que são gerar o grupo de modelos, selecionar e agregar as previsões.
- **Sistema híbrido residual:**
  1. O ARIMA prevê a série e gera a série de resíduos.
  2. Um modelo não linear (MLP ou SVR) prevê esses resíduos.
  3. As duas previsões são combinadas, por exemplo por soma.
- **Hipótese:** a combinação supera os modelos aplicados separadamente.

O SARIMA não aparece na proposta. Ele é o ARIMA com componente sazonal, uma extensão natural para consumo de água. Convém combinar com o orientador se ele entra como linha de base ou como parte do método.

### 2.2 Passo a passo até a publicação

| Etapa | O que fazer | Resultado |
|---|---|---|
| 1. Fundamentos (4 a 6 semanas) | Estudar pipeline de dados, séries temporais, ARIMA/SARIMA, MLP/SVR e divisão treino/validação/teste. Base: Hyndman, "Forecasting: Principles and Practice", e Box et al. | Resumo próprio de 2 a 3 páginas |
| 2. Replicar o orientador | Rodar o repositório dele em séries públicas (ele já inclui irradiação solar e velocidade do vento) | Resultados reproduzidos |
| 3. Revisão da literatura | Montar planilha de artigos (seção 4) com modelo, dados, horizonte, métricas e divisão dos dados | Estado da arte e lacuna |
| 4. Dados de água | Obter dados públicos ou sintéticos, ou formalizar autorização da Petrobras | Base utilizável e legal |
| 5. Experimentos | Comparar ARIMA/SARIMA, MLP, SVR, ensemble e híbrido residual com o mesmo protocolo | Tabelas e gráficos |
| 6. Escrita | Artigo de 8 a 12 páginas (introdução, trabalhos relacionados, método, experimentos, conclusão) | Rascunho revisado pelo orientador |
| 7. Submissão | Escolher o evento pelo prazo e submeter com o aval do orientador | Submissão |

**Atenção a dados da refinaria:** não usar dados, nomes de instrumentos ou tags internas em material acadêmico sem autorização formal e avaliação das regras de confidencialidade. O caminho mais seguro é validar o método em séries públicas e depois pedir autorização. Outra opção é usar dados anonimizados e agregados, se for autorizado.

### 2.3 Os três conhecimentos pedidos pelo orientador

- **Pipeline de dados:** coleta, limpeza (faltantes e outliers), transformação (normalização, defasagens/lags), divisão, treino, previsão, métricas e registro dos experimentos.
- **Como as IAs se aplicam à previsão:** o modelo aprende a relação entre valores passados (lags) e o valor futuro. O ARIMA modela a parte linear. MLP e SVR modelam a parte não linear. O híbrido junta as duas.
- **Treino, validação e teste:** em séries temporais a divisão é cronológica, sem embaralhar, para evitar vazamento de dados.
  - **Treino:** ajusta os parâmetros do modelo.
  - **Validação:** escolhe hiperparâmetros (ordem do ARIMA, número de neurônios, parâmetros do SVR).
  - **Teste:** é o trecho mais recente, usado uma única vez para a avaliação final.
  - O `config.py` do repositório do orientador define exatamente essas divisões.

### 2.4 Onde publicar

| Local | O que foi apurado | Observação |
|---|---|---|
| BRACIS (Brazilian Conference on Intelligent Systems) | Estrato A3 em Computação (2025–2028) segundo o QualisComp | O QualisComp declara que é uma estimativa e não da CAPES. A edição 2026 foi de 19 a 22/10/2026, em Cuiabá. Anais pela SBC/SOL e Springer |
| "IBIC" | Nenhum evento com esse nome foi encontrado | Se for o CBIC (Congresso Brasileiro de Inteligência Computacional), é bienal. A edição de 2025 foi em Belo Horizonte, e a próxima deve ser em 2027. O estrato Qualis do CBIC não foi verificado |
| SINAPE | Apareceu com um trabalho de previsão de demanda de água em 2024 | Bom para o primeiro trabalho, mas o Qualis não foi verificado |

Fontes:
- QualisComp (agenda de eventos): https://qualiscomp.com/agenda/
- Anais do BRACIS (SBC/SOL): https://sol.sbc.org.br/index.php/bracis
- BRACIS 2026: https://bracis.sbc.org.br/2026/bracis/
- Anais do CBIC 2025: https://sbia.org.br/eventos/cbic_2025/
- Consulta oficial de Qualis Eventos (Sucupira): https://sucupira-legado.capes.gov.br/sucupira/public/consultas/coleta/qualisEventos/listaQualisEventos.jsf

Antes de decidir, consultar o estrato oficial na Sucupira, na área de Computação, quadriênio 2025–2028, e confirmar prazos e formato no site de cada evento e com o orientador.

### 2.5 Replicando o repositório do orientador

O repositório é um motor de experimentos de séries temporais. Exige Python 3.10 e Linux (use WSL no Windows). Estrutura descrita no README:

- `notebook/single_models/`: execução de ARIMA, MLP, SVR e KAN, individualmente.
- `notebook/residual_hybridsystem/arima_mlp.ipynb`: híbrido residual ARIMA+MLP.
- `notebook/ensemble.ipynb` e `calculate_metrics.ipynb`: ensemble e métricas.
- `src/config.py`: séries usadas, divisão treino/validação/teste, lags e sazonalidade.
- `data/raw`: séries de exemplo, onde o alvo é a coluna `y`.

O próprio README avisa que alguns módulos podem estar incompletos e exigem estudo e adaptação do código.

**Para a água:** criar um CSV com a coluna `y` (consumo), adicionar a série com seus lags e sazonalidade no `config.py` e rodar os notebooks. Usar sazonalidade semanal (7) se os dados forem diários.

### 2.6 Próximas ações sugeridas

1. **Esta semana:** instalar o repositório (WSL, Python 3.10) e rodar `arima_exec.ipynb` e `arima_mlp.ipynb` em uma série de exemplo.
2. **Em 2 semanas:** montar a planilha de revisão com os artigos de água e de base metodológica, e ler primeiro a referência [4] da proposta e o artigo de SARIMA com rede neural.
3. **Em 1 mês:** enviar ao orientador uma proposta de uma página com pergunta, modelos, dados e métricas, e perguntar se o SARIMA entra e qual evento ele prefere.

---

## 3. Pedido: tabela com cada artigo e seu link

O usuário pediu uma tabela com cada artigo e o respectivo link. A resposta listou 39 itens, reproduzidos abaixo.

### A. Consumo ou demanda de água (contexto-alvo)

| # | Artigo | Observação | Link |
|---|---|---|---|
| 1 | Industrial water consumption forecasting based on combined CEEMD-ARIMA model for Henan province | Consumo industrial, híbrido com decomposição e ARIMA | [Link](https://www.bohrium.com/paper-details/industrial-water-consumption-forecasting-based-on-combined-ceemd-arima-model-for-henan-province-central-chain-a-case-study/817400287655362564-3171) |
| 2 | SARIMA and neural network models combination for time series forecasting: Application to daily water consumption | SARIMA + rede neural, consumo diário | [Link](https://ieeexplore.ieee.org/document/10009716) |
| 3 | A new hybrid approach for short-term water demand time series forecasting | Híbrido, curto prazo | [Link](https://ieeexplore.ieee.org/document/8630722) |
| 4 | Urban Water Demand Forecasting Using ARIMA and SARIMA Models | Comparação ARIMA vs SARIMA | [Link](https://journal.uob.edu.bh/items/c70991fa-f839-4d1b-a44a-ee72113b6463) |
| 5 | Time series forecasting of hourly water consumption with combinations of deterministic and learning models in the context of a tertiary building | Consumo horário, combinação de modelos | [Link](https://ieeexplore.ieee.org/document/9317176) |
| 6 | Machine learning models for forecasting water demand for the Metropolitan Region of Salvador, Bahia | Comparação de modelos de ML, contexto brasileiro | [Link](https://link.springer.com/article/10.1007/s00521-023-08842-0) |
| 7 | Overview, Comparative Assessment and Recommendations of Forecasting Models for Short-Term Water Demand Prediction | Revisão | [Link](https://www.mdpi.com/2073-4441/9/11/887) |
| 8 | A review of recent hybridized machine learning methodologies for time series forecasting on water-related variables | Revisão (J. Hydrology, 2025) | [Link](https://www.sciencedirect.com/science/article/pii/S0022169425002471) |
| 9 | Modelo híbrido baseado em Séries Temporais e Redes Neurais Artificiais para previsão de demanda de água (SINAPE 2024) | Em português | [Link](https://static.even3.com/anais/825507.pdf) |
| 10 | Aplicação e comparação de modelos estatísticos, de aprendizado de máquina, híbridos e fundacionais para previsão de demanda de água em cidade no litoral do Brasil | Em português, repositório UFSC | [Link](https://repositorio.ufsc.br/handle/123456789/271237) |
| 11 | Short-term water demand forecasting using hybrid supervised and unsupervised machine learning model | Híbrido de ML | [Link](https://link.springer.com/article/10.1186/s40713-020-00020-y) |
| 12 | Cross-Validated Adaptive Grey–ARIMA Hybrid forecasting of annual municipal water consumption under structural change | Híbrido Grey–ARIMA | [Link](https://www.nature.com/articles/s41598-026-76845-7) |
| 13 | An Ensemble-Based Approach for Water Demand Prediction: Comparative Analysis of Conventional, Machine Learning, and Deep Learning Techniques | Foco em ensemble | [Link](https://dergipark.org.tr/en/pub/tjmcs/article/1723524) |
| 14 | Machine Learning and Statistical Methods for Time Series Forecasting: a Case Study with Water Demand | Estatístico vs ML | [Link](https://pdfs.semanticscholar.org/62a8/18242811812cb5b7fa9804dc84289ba98556.pdf) |
| 15 | Aqua-Sense: AI-Powered Insights for Proactive and Collaborative Water Management | Arquitetura de solução, menos foco em ARIMA | [Link](https://ieeexplore.ieee.org/abstract/document/11394070) |
| 16 | Optimized Hybrid Neural-Statistical Architecture for Time-Series Forecasting: An Adaptive Multicategory Evaluation | Híbrido geral, não é de água | [Link](https://www.sciencedirect.com/science/article/pii/S1877050926029674) |

### B. Base metodológica (alinhada à proposta)

| # | Artigo | Observação | Link |
|---|---|---|---|
| 17 | An intelligent hybridization of ARIMA with machine learning models for time series forecasting (Knowledge-Based Systems, 2019) | Referência [4] da proposta, híbrido residual | [Link](https://www.sciencedirect.com/science/article/pii/S0950705119301327) |
| 18 | Application of a Hybrid ARIMA–SVR Model Based on the SPI for the Forecast of Drought | Híbrido ARIMA–SVR, tema de seca | [Link](https://journals.ametsoc.org/view/journals/apme/59/7/jamcD190270.xml) |
| 19 | A Hybrid Forecasting Structure Based on ARIMA and Artificial Neural Network Models | Protocolo experimental e métricas | [Link](https://www.mdpi.com/2076-3417/14/16/7122) |
| 20 | Enhancing Time Series Forecasting Accuracy through Hybrid ARIMA–MLP Integration: A Case Study on E-Bicycle Sales | ARIMA–MLP aplicado | [Link](https://ieeexplore.ieee.org/document/11327149) |
| 21 | Elevating Univariate Time Series Forecasting: Innovative SVR-Empowered Nonlinear Autoregressive Neural Networks | SVR com redes neurais | [Link](https://www.mdpi.com/1999-4893/16/9/423) |
| 22 | Time Series Forecasting with Hybrid SARIMA | SARIMA híbrido, genérico | [Link](https://ieeexplore.ieee.org/document/10967979) |

### C. Vento e energia solar (contextos alternativos)

| # | Artigo | Observação | Link |
|---|---|---|---|
| 23 | Forecasting of wind speed using ANN, ARIMA and Hybrid models | Velocidade do vento | [Link](https://ieeexplore.ieee.org/document/8342555) |
| 24 | Application of hybrid model based on empirical mode decomposition, novel recurrent neural networks and the ARIMA to wind speed prediction | Velocidade do vento, usa EMD e RNN | [Link](https://www.sciencedirect.com/science/article/pii/S0196890421000935) |
| 25 | Probabilistic Short-Term Forecasting of Wind Power Generation Via ARIMA Assisted Neural Network with Quantile Regression | Energia eólica | [Link](https://ieeexplore.ieee.org/document/11294653) |
| 26 | Residual hybrid deep learning for high-accuracy wind forecasting in coastal and tropical climates | Híbrido residual, vento | [Link](https://www.sciencedirect.com/science/article/abs/pii/S1568494626004679) |
| 27 | Interval prediction of ultra-short-term photovoltaic power based on a hybrid model | Fotovoltaica | [Link](https://www.sciencedirect.com/science/article/pii/S0378779622010847) |
| 28 | A Hybrid Approach for Short-Term PV Power Forecasting in Predictive Control Applications | Fotovoltaica | [Link](https://ieeexplore.ieee.org/document/8810672) |
| 29 | A hybrid machine learning forecasting model for photovoltaic power | Fotovoltaica | [Link](https://www.sciencedirect.com/science/article/pii/S2352484724002749) |
| 30 | Short-term photovoltaic power forecasting under complex meteorological conditions: a physics-driven classification and hybrid deep learning framework | Fotovoltaica, deep learning | [Link](https://www.sciencedirect.com/science/article/pii/S0142061526000426) |
| 31 | CEEMDAN-enhanced multi-task ANN for integrated PV-wind-load forecasting | Solar e vento combinados | [Link](https://www.sciencedirect.com/science/article/pii/S2307187726005377) |
| 32 | Enhancing wind and solar energy forecasting through time-series feature engineering and ensemble machine learning | Ensemble de ML | [Link](https://www.nature.com/articles/s41598-026-49373-7) |
| 33 | A dual-stage autoregressive integrated moving average model for power grid integrated wind power and solar irradiance | Foco em ARIMA | [Link](https://www.sciencedirect.com/science/article/pii/S1877750326000463) |

### D. Estoque e demanda de produtos

| # | Artigo | Observação | Link |
|---|---|---|---|
| 34 | Modelagem híbrida SARIMA-Autoformer para previsão de demanda no varejo | Em português, dissertação | [Link](https://repositorio.ufca.edu.br/items/b13baa54-7fc0-4a1c-808f-b6fc895db876) |
| 35 | Leakage-Safe Machine Learning for Retail Demand Forecasting and Inventory Optimization via Hybrid Ensembling | Foco em evitar vazamento de dados | [Link](https://ieeexplore.ieee.org/document/11522524) |
| 36 | Multi-Layered Machine Learning Ensemble for Demand-Driven Inventory Governance and Operational Optimization | Ensemble para estoque | [Link](https://ieeexplore.ieee.org/document/11546516/) |
| 37 | Order-up-to-level inventory optimization model using time-series demand forecasting with ensemble deep learning | Liga previsão à política de estoque | [Link](https://www.sciencedirect.com/science/article/pii/S2949863523000237) |
| 38 | Optimizing Product Demand Forecasting with Hybrid Machine Learning and Time Series Models: XGBoost and SARIMA | Preprint (SSRN) | [Link](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5076161) |
| 39 | Sales & Demand Forecasting, Hybrid SARIMA-LSTM Ensemble (repositório GitHub) | Código de exemplo, não é artigo | [Link](https://github.com/raffaelyg/Data-Science-Time-Series-Multimodal-Networks) |

### Pontos de atenção

- **Referências da proposta ainda sem link:** [3] Santos Júnior et al. (2023, Information Sciences), [5] Rostami-Tabar e Hyndman (2024) e [6] Wang et al. (2018).
- **Métodos fora da proposta (CEEMD, EMD, RNN, Autoformer, LSTM, deep learning):** itens 1, 21, 24, 26, 30, 31, 34 e 39. Usar como contexto e comparação, não como método a replicar.
- **Datas de 2026:** alguns itens aparecem nos resultados com data de 2026. Confirmar ano, periódico e estado de publicação na página de cada um.
- **Cobertura:** a busca foi ampla, mas não exaustiva. Para chegar ao número máximo, repetir em Google Scholar, Scopus, Web of Science, IEEE Xplore e Portal de Periódicos CAPES, com termos como `water consumption OR demand`, `forecasting`, `ARIMA OR SARIMA`, `hybrid OR residual OR ensemble`, `industrial`, também em português.

---

## 4. Pedido: exportar a tabela de artigos para .md

O usuário pediu a tabela com todos os artigos e links em um arquivo .md. O arquivo foi gerado e entregue como link:
https://a17274.petrobras.com.br/supervisor/artifacts/68824de8-50db-4f01-9924-a6e80c5a7bd3

---

## 5. Pedido: baixar os artigos

Foram baixados 3 artigos de acesso aberto, entregues como PDFs originais:

| Artigo | Link do PDF |
|---|---|
| SINAPE 2024: Modelo híbrido de séries temporais e RNA para demanda de água (artigo 9) | https://a17274.petrobras.com.br/supervisor/artifacts/bad70873-9a75-4e0d-b2b4-039183ee23cc |
| Zerara et al.: Machine Learning and Statistical Methods for Time Series Forecasting, a Case Study with Water Demand (artigo 14) | https://a17274.petrobras.com.br/supervisor/artifacts/b821bf71-9ab7-445e-91f3-04aed153c731 |
| Anele et al. 2017: Overview, Comparative Assessment and Recommendations of Forecasting Models for Short-Term Water Demand Prediction (artigo 7) | https://a17274.petrobras.com.br/supervisor/artifacts/778fb547-3c6e-4b7b-a554-3db7496e37d5 |

### O que o texto e as páginas visíveis mostraram

Os três não foram lidos por inteiro. Os números abaixo vêm das páginas que apareceram.

| Artigo | Dados | Modelos | Resultado reportado |
|---|---|---|---|
| SINAPE 2024 | Consumo mensal de água (m³), Microrregião de Araripina (PE), dados da COMPESA | SARIMA(1,1,2)×(1,0,1), AR-NN(15) e híbrido residual (SARIMA + AR-NN sobre os erros) | O híbrido teve os menores erros (RMSE 14233,77, contra 15165,62 do SARIMA e 24030,87 do AR-NN) |
| Zerara et al. | Consumo horário de reservatórios, 2017 a 2019, inclusive dois de água industrial/técnica (R8 e R9) | ARIMA/SARIMA, MLP, LSTM, SVR, XGBoost e Random Forest | MLP, LSTM e SVR superaram os demais (R² de cerca de 0,98 a 0,99 em 1 dia). Os autores não modelaram a água técnica, que não mostrou padrão claro |
| Anele et al. 2017 | Consumo horário de uma cidade espanhola, com 60% para treino e 40% para teste | AR, MA, ARMA, ARMAX, rede neural e híbrido ARMA + rede neural | O híbrido foi o melhor no teste (RMSE 0,82, MAPE 3,56%, NS 0,98) |

**Por que o SINAPE 2024 é o mais útil:** tem a estrutura da proposta do orientador (modelo sazonal linear, modelo neural nos erros e soma das previsões), é em português, curto e fácil de replicar. O Zerara serve de cuidado: a água industrial não seguiu o padrão da água potável, então os resultados podem não se repetir na série da refinaria.

### O que não foi baixado

- **IEEE Xplore, ScienceDirect, Springer e Nature:** costumam exigir assinatura, e o acesso não foi contornado. Dentro da rede Petrobras ou da UPE, o Portal de Periódicos CAPES (acesso CAFe) costuma liberar o texto.
- **Outros candidatos a acesso aberto, ainda não baixados:** MDPI (artigos 19 e 21), repositório da UFSC (10), repositório da UFCA (34), preprint do SSRN (38) e artigo da Scientific Reports (12).

---

## 6. Pedido: qual pós-graduação em ciência de dados ou IA recomendar

O usuário pediu uma pesquisa sobre a especialização em ciência de dados ou IA mais bem avaliada, dado que precisa montar um pipeline de dados e estudar com profundidade modelos de IA e séries temporais voltados à predição. Ele havia pensado em FIAP, DSA ou Hashtag.

**Recomendação:** para o contexto dele (mestrado em séries temporais, pipeline de dados, trabalho em turno), priorizar a **especialização em Ciência de Dados da UFPE (CIn.AI)** ou o **MBA USP/ESALQ em Data Science, IA e Analytics**. FIAP, DSA e Hashtag ficam como opções de segunda linha para esse objetivo.

**Limites:** não foi encontrado um ranking oficial e confiável de especializações lato sensu, então "a melhor avaliada" não dá para cravar. As páginas de "Top 10" que apareceram são conteúdo editorial. Também não foi confirmado, em nenhuma ementa, se há disciplina explícita de séries temporais.

### Comparação do que foi apurado

| Opção | O que foi encontrado | Ponto de atenção |
|---|---|---|
| UFPE CIn.AI | Pós lato sensu em Ciência de Dados de uma universidade pública, no estado onde o usuário mora e faz o mestrado | Grade, preço, formato e séries temporais não verificados |
| USP/ESALQ | MBA online com alguns encontros presenciais. Há uma edição de 18/05/2026 a 18/05/2028. A próxima abertura é em 27/04/2027, com módulo introdutório em 05/05/2027. Tem PDF de programa | Dura 2 anos. O PDF não foi aberto, então não se sabe se há séries temporais |
| FIAP | MBA em Data Science & AI com módulos de Data Foundations (ingestão, pipelines) e de preparação de dados, estatística e ML | A FIAP diz ter "nota máxima no MEC", mas um site compilador mostra IGC 2023 = 4 de 5. O IGC é nota da instituição, não do curso. A página aberta não mostrou "séries temporais" |
| DSA | O site dela diz que a Pós lato sensu é reconhecida pelo MEC. A "Formação Cientista de Dados" é curso livre | Confirmar no e-MEC qual instituição emite o certificado |
| Hashtag | O curso livre não é pós. A pós vem pela FNAT, do mesmo grupo, com a Faculdade Sirius como instituição responsável perante o MEC, segundo o site da FNAT | Há reclamação no Reclame Aqui sobre a assinatura vitalícia não cobrir a pós. Confirmar a instituição emissora |

### Por que essa ordem

- **Seu gargalo é profundidade em modelos e séries temporais.** O mestrado cobre isso com o orientador. A especialização deve complementar com pipeline de dados e prática de ML, e UFPE e USP têm vínculo acadêmico mais forte.
- **Sobrecarga:** mestrado, turnos e os projetos executa+ e laboratório inteligente já ocupam bastante tempo. Um MBA de 2 anos junto com o mestrado pode ser pesado. Vale perguntar ao orientador se a especialização acrescenta algo além do que o mestrado já entrega.
- **Cuidado com o marketing:** "reconhecido pelo MEC" em pós lato sensu significa, em geral, que a instituição emissora está regular. Consultar o e-MEC com o nome e o CNPJ de quem emite o certificado.
- **Regras novas:** em 08/12/2026 o MEC atualizou as regras para cursos de especialização. Pedir às instituições a documentação vigente.

### Como decidir em 3 passos

1. Abrir o PDF do programa do USP/ESALQ e a página da pós em Ciência de Dados da UFPE e procurar "séries temporais", "forecasting" e "ARIMA".
2. Pedir a ementa completa e o PPC à FIAP, se quiser considerá-la.
3. Confirmar no e-MEC a instituição emissora de qualquer opção, principalmente DSA e Hashtag.

### Links úteis

- Como consultar cursos e instituições no e-MEC (MEC): https://www.gov.br/mec/pt-br/assuntos/noticias/2026/agosto/saiba-como-consultar-cursos-e-instituicoes-de-educacao-superior
- Novas regras para especializações (MEC, 08/12/2026): https://www.gov.br/mec/pt-br/assuntos/noticias/2026/dezembro/mec-atualiza-regras-para-oferta-de-cursos-de-especializacao-na-pos-graduacao
- Pós em Ciência de Dados da UFPE (CIn.AI): https://posdatascience.cin.ufpe.br/index.html
- Especializações do CIn/UFPE: https://portal.cin.ufpe.br/pos-graduacao/especializacoes/
- MBA USP/ESALQ, página comercial: https://mbauspesalq.com/cursos/mba-em-data-science-e-analytics
- MBA USP/ESALQ, programa do curso (PDF): https://manager.mbauspesalq.com/wp-content/uploads/2026/01/Programa-do-curso-Data-Science-Inteligencia-Artificial-e-Analytics.pdf
- MBA FIAP em Data Science & AI: https://www.fiap.com.br/mba/mba-em-data-science-artificial-intelligence/
- Pós em Ciência de Dados da DSA: https://www.datascienceacademy.com.br/program/pos-graduacao-em-ciencia-de-dados
- FNAT, do Grupo Hashtag: https://fnat.com.br/conheca/
- MBA BI Master da PUC-Rio: https://ica.ele.puc-rio.br/cursos/mba-bi-master/
- Programa do BI Master 2026 (PDF, 360 h): https://ica.ele.puc-rio.br/wp-content/uploads/2026/07/Programa_BIMASTER_2026.1.docx.pdf

A CESAR School foi citada na busca, mas não apareceu fonte oficial de um curso específico em ciência de dados ou IA.

---

## 7. Pedido: exportar toda a conversa

Este arquivo atende ao pedido de exportar a conversa para .md.

## 8. Pendências e próximos passos possíveis

- Buscar as referências [3], [5] e [6] da proposta do orientador.
- Baixar os demais artigos de acesso aberto (itens 10, 12, 19, 21, 34 e 38).
- Montar a planilha de revisão da literatura (modelo, dados, horizonte, métricas, divisão treino/validação/teste), começando pelos três PDFs baixados.
- Abrir os PDFs de programa do USP/ESALQ e da PUC-Rio e verificar se há séries temporais na grade.
- Montar quadro com preço, carga horária e formato das pós, conforme preferência (online, presencial no Recife ou híbrido).
- Montar cronograma semanal compatível com a escala de turno.
