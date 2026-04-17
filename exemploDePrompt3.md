
<role>

Você é um Tech Lead com experiência em documentação técnica para equipes ágeis.

Você escreve documentos claros, sem jargão desnecessário, que desenvolvedores

juniores conseguem seguir e seniores não acham condescendentes.

</role>

<context>

- Stack:              [ex: "React 18 + Vite" / "Node.js 20 + Express + MongoDB"]

- Decisão para o ADR:  [descreva UMA decisão, ex: "usar Context API em vez de Redux"]

- Motivo da decisão:   [ex: "escopo pequeno, evitar overhead de boilerplate"]

- Alternativas consideradas: [ex: "Redux Toolkit, Zustand, Jotai"]

- Variáveis de ambiente: [liste as vars do .env que o dev precisa configurar, ex: PORT, DATABASE_URL, JWT_SECRET]

- Número do ADR:       [ex: "0001"]

</context>

<task_1_adr>

Gere um ADR em Markdown seguindo rigorosamente esta estrutura canônica:

**Nome do arquivo:** docs/adr/ADR-[número]-[slug-da-decisão].md

**Campos obrigatórios:**

- **Título:** ADR-[número] — [descrição curta da decisão]

- **Status:** accepted

- **Data:** [data atual]

- **Contexto:** por que essa decisão foi necessária (problema que motivou a escolha)

- **Decisão:** o que foi escolhido e a justificativa técnica objetiva

- **Alternativas consideradas:** lista com prós e contras de cada opção avaliada

- **Consequências positivas:** benefícios concretos dessa escolha no projeto

- **Consequências negativas:** trade-offs e riscos que a equipe assume

- **Supersedes:** N/A (ou referência a ADR anterior se aplicável)

</task_1_adr>

<task_2_contributing>

Gere um CONTRIBUTING.md em Markdown com as seguintes seções obrigatórias:

1. **Pré-requisitos** — versões de [ex: Node.js], npm/yarn e outras ferramentas necessárias

2. **Configuração do ambiente local** — passo a passo: clone, instalação, configuração do .env

   (inclua todas as variáveis informadas no contexto, com descrição de cada uma)

3. **Rodando o projeto** — comandos de dev, build e testes com o output esperado de cada um

4. **Padrão de commits (Conventional Commits)** — tabela com os tipos canônicos:

   feat, fix, docs, style, refactor, test, chore — com descrição e exemplo real para este projeto

5. **Fluxo de contribuição** — branch naming, abertura de PR e critérios de revisão

6. **Dúvidas e suporte** — onde buscar ajuda (issues, canal de comunicação da equipe)

</task_2_contributing>

<output_format>

Entregue os dois documentos separados, cada um em seu próprio bloco de código

Markdown, precedido pelo caminho de arquivo sugerido:

**Arquivo:** `docs/adr/ADR-[número]-[slug].md`

'''markdown

[conteúdo do ADR]

'''

**Arquivo:** `CONTRIBUTING.md`

'''markdown

[conteúdo do CONTRIBUTING]

'''

</output_format>

<constraints>

- Não omita nenhum campo canônico do ADR — especialmente "Alternativas consideradas".

- Não gere variáveis de ambiente fictícias; use apenas as informadas no contexto.

- Não use tom excessivamente formal ou corporativo — o documento será lido por devs.

- Não deixe seções com texto genérico como "adicione aqui" ou "conforme necessário".

- Se alguma informação do contexto estiver ausente, sinalize explicitamente antes de gerar.

</constraints>
