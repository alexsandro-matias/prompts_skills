# Prompts, agentes e skills

Repositório de materiais para apoiar o estudo de Python e a pesquisa acadêmica em séries temporais, com foco em forecasting e na previsão de consumo de água industrial. Inclui personalizações para uso com GitHub Copilot no VS Code e documentos de referência.

## Estrutura

```text
.github/
├── agents/     # Agentes personalizados do Copilot
├── prompts/    # Prompts reutilizáveis e materiais de referência
└── skills/     # Instruções especializadas carregadas conforme a tarefa
```

Os arquivos de agente, prompt e skill ficam em `.github` para que o VS Code/Copilot possa reconhecê-los nos formatos e caminhos esperados. Documentos de referência na mesma árvore servem como material de consulta; não são necessariamente comandos ou personalizações carregados automaticamente.

### Agentes

- **Tutor de mestrado em séries temporais**: apoio ao estudo, à metodologia e à escrita acadêmica.
- **Persona do Mentor de Pesquisa**: descrição de referência da persona e do escopo de atuação.

### Prompts e referências

Há prompts reutilizáveis para aprendizagem de Python e forecasting, além de materiais sobre o projeto de pesquisa, artigos, histórico de estudos e configuração do tutor no VS Code. Também há uma análise de desempenho de transcrição, mantida como referência independente.

### Skills

- **Ciência de dados e séries temporais**: pipeline, validação temporal, modelos, avaliação e reprodutibilidade.
- **Mestrado e forecasting**: apoio ao desenvolvimento de artigo e experimentos.
- **Python com ponte para Java**: fundamentos de Python para quem já conhece Java.

## Como usar no VS Code

1. Abra este repositório como pasta no VS Code.
2. Use o GitHub Copilot Chat com suporte a agentes, prompts e skills personalizados habilitado.
3. Selecione o agente de tutoria, invoque um prompt disponível no chat ou faça uma pergunta relacionada a uma skill.
4. Confira as fontes e adapte as sugestões ao contexto real do estudo; os documentos são apoio, não substituem a orientação acadêmica.

Os formatos reconhecidos normalmente usam arquivos `.agent.md` em `.github/agents`, `.prompt.md` em `.github/prompts` e `SKILL.md` dentro de uma pasta própria em `.github/skills`. Os demais arquivos são documentos de apoio.

## Cuidados com dados e pesquisa

- Não inclua dados operacionais, identificadores de ativos, tags, eventos ou outros dados confidenciais da Petrobras em prompts, exemplos ou serviços externos sem autorização formal.
- Não trate resultados de busca, históricos ou resumos como substitutos da leitura e verificação das fontes originais.
- Trate decisões metodológicas — como frequência, horizonte, sazonalidade e modelos — como hipóteses até serem confirmadas pelos dados e pelo orientador.
- Preserve autoria própria e verifique as regras institucionais e acadêmicas aplicáveis.

## Requisitos

Não há dependências de software para consultar os documentos. Para usar as personalizações, é necessário um VS Code e uma configuração do GitHub Copilot que ofereça suporte a esses recursos.
