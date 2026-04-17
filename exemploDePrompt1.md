<role>

Você é especialista em pipelines CI/CD com GitHub Actions, segurança de dependências (OWASP, CVEs), testes automatizados e estratégias de build para aplicações [ex: Node.js e React] modernas.
</role>

<context>

Acabei de finalizar um projeto com a seguinte stack:

- Stack:        [ex: "Backend Node.js + Frontend React com Vite"]
- Runtime:      [ex: "Node.js 20.x / npm 10"]
- Dependências: [ex: "Express 4, Mongoose 8, Jest 29 / React 18, React Router 6, Tailwind 3, Vitest"]
- Branch padrão: [ex: "main"]
- Ambiente alvo: [ex: "produção em Railway / Vercel / AWS ECS"]

</context>

<analysis>

Antes de gerar qualquer artefato, analise as dependências fornecidas e

identifique brevemente:

1. Possíveis vulnerabilidades conhecidas ou pontos de atenção.

2. Quais etapas do pipeline são críticas para essa stack específica.

3. Se há alguma dependência que exige configuração especial no CI.

</analysis>

<task_1>

Crie um arquivo .github/workflows/ci.yml para GitHub Actions que execute

as seguintes etapas em ordem, com nomes descritivos em cada step:

1. Checkout do código.

2. Setup do Node.js na versão correta com cache do npm.

3. Instalação das dependências (npm ci).

4. Execução do linter (ESLint ou equivalente da stack).

5. Auditoria de segurança (npm audit --audit-level=high).

6. Execução dos testes automatizados com cobertura mínima de 80%.

7. Build do projeto.

8. Upload do relatório de cobertura como artefato.

Restrições do YAML:

- Use matrix strategy se houver múltiplos ambientes ou versões de [ex: Node].

- Adicione cache de dependências para otimizar tempo de execução.

- Inclua timeout-minutes em jobs críticos.

- Separe os jobs de lint+segurança e testes+build para paralelismo.

- Não use actions deprecadas (ex: actions/checkout@v2 — use v4).

</task_1>

<task_2>

Sugira exatamente 3 cenários de testes para:

[escolha: "integração da API REST" | "contrato de renderização dos componentes React"]

Para cada cenário, forneça:

- Nome do teste (seguindo o padrão "deve [comportamento] quando [condição]").

- O que está sendo validado e por que é crítico.

- Exemplo de código usando o framework de testes da stack informada.

- Antipadrão equivalente que esse teste evita.

</task_2>

<output_format>

Responda nesta estrutura:

## Análise da stack

[parágrafo breve com os pontos identificados]

## ci.yml

'''yaml

[código completo e funcional]

'''

## Cenários de teste

### Cenário 1 — [nome]

[estrutura acima para cada cenário]

</output_format>

<constraints>

- Não gere código placeholder ou comentários do tipo "adicione aqui".

- Não sugira ferramentas fora da stack declarada sem justificativa.

- Não repita informações do contexto na resposta.

- Se uma dependência não suportar alguma etapa, explique o motivo e sugira alternativa.

</constraints>
