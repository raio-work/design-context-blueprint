# design-context-blueprint

Blueprint de um **Design Context**: a base versionada onde moram todas as decisões e assets de design de uma marca (ou multi-marcas) e do seu ecossistema de produtos, escrita como instruções semânticas que pessoas e agentes conseguem ler e seguir.

> **Status: v0.1.0 · só estrutura.** Ainda não há conteúdo de marca. Este repositório será preenchido a partir de uma marca real com Design System existente e servirá de referência para todos os próximos projetos.

## Por que este repositório existe

O compromisso do projeto é:

> Estruturar as decisões e assets de design de uma marca (ou multi-marcas) e seu ecossistema de produtos, do conceito à entrega do Design System para a camada consumidora, por meio de uma estrutura de instruções semânticas que eliminem a necessidade de uma ferramenta de protótipo e permita que a construção, seja em qual estágio for, de forma agêntica (design in code via MCP, Agent, Skill, LLM).

Na prática, isso significa que **a decisão de design mora aqui, em texto versionado**, e não num arquivo de ferramenta de protótipo. Qualquer ferramenta (IDE + LLM, canvas, gerador de telas) lê o mesmo contexto.

## Documentos de referência

| Documento | O que define |
| --- | --- |
| [Agent-Ready Design Context v0.1.0](https://claude.ai/artifact/RWDawvaq1s4sWYvRHDuqKd) | **O que** está decidido e onde mora: camadas, formato dos registros, arquitetura e governança |
| [Design Ops para Design Agêntico v0.1.1](https://claude.ai/artifact/5BbUSrGFPZJh3DDTVhCWMp) | **Como** o time estuda, propõe e aprova mudanças, e como o produto é construído a partir delas |

## As quatro camadas

A dependência vai numa direção só. Uma camada pode referenciar a de cima, nunca a de baixo.

```text
Marca  →  Experiência  →  Design System  →  Produto e jornadas
brands/   experience/     system/            product/
```

## Mapa do repositório

```text
design-context-blueprint/
├── AGENTS.md          # instrução canônica para agentes (porta de entrada)
├── CLAUDE.md          # só aponta para o AGENTS.md
├── CHANGELOG.md       # o que mudou em registros current
├── llms.txt           # gerado: índice da base para LLMs
├── .github/           # CODEOWNERS, templates de PR e de issue
├── brands/            # Camada 1: uma pasta por marca
├── experience/        # Camada 2: princípios, look & feel, conteúdo, a11y, estados
├── system/            # Camada 3: tokens, fundamentos, componentes, padrões, templates
├── product/           # Camada 4: ecossistema, personas, jornadas, fluxos
├── decisions/         # registros de decisão entre camadas (DEC-NNN)
├── ops/               # processo de Design Ops (como o contexto evolui)
├── skills/            # Agent Skills (SKILL.md) para tarefas de design
├── mcp/               # servidor MCP que servirá registros e tokens
└── _meta/             # templates, schemas e glossário da própria base
```

Cada pasta tem um `README.md` explicando por que ela existe, o que entra, o que não entra e quem é dono.

## Conceitos-chave

- **Registro:** um arquivo Markdown com front matter (`kind`, `id`, `authority`, `owners`...) que diz o que vale hoje, por quê, quem é dono e como verificar. Templates em [`_meta/templates/`](_meta/templates/).
- **Autoridade:** `draft` não governa, `current` governa, `archived` traz motivo e substituto. Só `current` vale para agentes e revisores.
- **Tokens são normativos, prosa é racional:** valores exatos ficam em tokens [DTCG 2025.10](https://www.designtokens.org/tr/2025.10/); o porquê fica em Markdown ao lado.
- **Regras com força declarada:** MUST, MUST NOT, SHOULD, SHOULD NOT.
- **Fonte única, saídas geradas:** `DESIGN.md` por marca, `llms.txt`, índice do `AGENTS.md` e respostas do MCP são gerados a partir dos registros. Ninguém edita saída gerada à mão.

## Como contribuir (v0)

Enquanto estivermos na v0:

- Commits vão direto na `main`, sem PR obrigatório.
- Donos ainda não definidos: o [CODEOWNERS](.github/CODEOWNERS) tem placeholders.
- Sem CI ou automação. As saídas "geradas" ficam como placeholders.

A partir da v1 (primeiro uso em produto real), toda mudança entra por branch e PR, revisada pelos donos da camada. O processo completo está em [`ops/`](ops/).

Para criar um registro novo:

1. Copie o template do tipo certo em [`_meta/templates/`](_meta/templates/).
2. Preencha o front matter, começando com `authority: draft`.
3. Escreva no presente do indicativo, com regras MUST/SHOULD, exemplo e contraexemplo.
4. Pesquisa e alternativas descartadas vão para um registro de decisão em [`decisions/`](decisions/), não para o registro.

## Versionamento

[SemVer](https://semver.org/lang/pt-BR/) aplicado à base. Em 0.x as regras ainda podem mudar. Mudança de regra sobe o MINOR, correção de redação sobe o PATCH. A 1.0.0 marca o primeiro uso em um produto real. Histórico em [CHANGELOG.md](CHANGELOG.md).
