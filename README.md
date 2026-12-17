# design-context-blueprint

Blueprint de um **Design Context** (Contexto de Design): a base versionada que guarda todas as decisões e assets de design de uma marca (ou multi-marcas) e do seu ecossistema de produtos, escritas como registros de texto que pessoas e agentes conseguem ler e seguir.

> **v0.3.0 · só estrutura.** Ainda não há conteúdo de marca. A base será preenchida a partir de uma marca real com Design System existente e servirá de referência para todos os próximos projetos.

Documentos de orientação em [`docs/`](docs/): [Agent-Ready Design Context](docs/design-context.md) (o que é a base e como se organiza) e [Design Ops para Design Agêntico](docs/design-ops.md) (como ela evolui). Este repositório é a implementação deles, e os dois evoluem aqui.

## Compromisso

> Estruturar as decisões e assets de design de uma marca (ou multi-marcas) e seu ecossistema de produtos, do conceito à entrega do Design System para a camada consumidora, por meio de uma estrutura de instruções semânticas que eliminem a necessidade de uma ferramenta de protótipo e permita que a construção, seja em qual estágio for, de forma agêntica (design in code via MCP, Agent, Skill, LLM).

Tudo nesta base é avaliado contra esse compromisso: cada decisão de design existe como texto versionado, legível por pessoas e por agentes, e não como um arquivo de ferramenta de protótipo.

## O que é um Design Context

O conjunto de decisões de design entregue a quem constrói (pessoa ou agente) como contexto. O termo segue o uso de mercado (Atlassian, Figma, DESIGN.md). **Design System é uma das camadas** do Design Context, não o todo.

A base é **agnóstica de ferramenta e de plataforma**: são arquivos Markdown, JSON e YAML num repositório Git, que pode estar em GitHub, GitLab, Bitbucket ou qualquer outro serviço. Nada aqui depende de uma ferramenta de design ou de um provedor de Git.

## Assets em cinco camadas

A dependência vai numa direção só: uma camada referencia a de cima, nunca a de baixo.

```text
Marca  →  Concept  →  Guidelines  →  Design System  →  Produto e jornadas
brands/   concept/    guidelines/    system/            product/
```

### Camada 1. Marca · [`brands/`](brands/)

Uma pasta por marca: plataforma de marca (propósito, posicionamento, personalidade), identidade verbal (tom de voz), identidade visual (logo, cor, tipo, iconografia, imagem) e tokens primitivos.

### Camada 2. Concept · [`concept/`](concept/)

A visão de como a experiência pode vir a ser: visão, look & feel, referências, fluxos-chave e a passagem para o Design System. Vem antes do Design System e orienta a construção dele. Nunca é fonte para tela de produto.

### Camada 3. Guidelines · [`guidelines/`](guidelines/)

As regras que valem para qualquer marca e produto: princípios testáveis (XP1, XP2...), acessibilidade, usabilidade, conteúdo e estados do usuário, do sistema e do agente.

### Camada 4. Design System · [`system/`](system/)

Tokens semânticos e de componente (DTCG 2025.10, com resolver marca × modo), fundamentos, contratos de componente, famílias e padrões, templates de página e o mural, referência oficial de composição.

### Camada 5. Produto e jornadas · [`product/`](product/)

Fase seguinte: ecossistema de produtos, personas, jornadas e fluxos como especificação.

### Transversal. Governança do conhecimento

| Pasta | Para quê |
| --- | --- |
| [`decisions/`](decisions/) | Registros de decisão para mudanças entre camadas (`DEC-NNN`) |
| [`ops/`](ops/) | Processo de Design Ops: como o time investiga um desafio, estuda, propõe e aprova mudanças nesta base |
| [`skills/`](skills/) | Agent Skills para tarefas de design (analisar desafio, analisar interface, montar briefing de design) |
| [`mcp/`](mcp/) | Servidor MCP que servirá registros e tokens |
| [`_meta/`](_meta/) | Templates por tipo de registro, schema do front matter, donos, glossário, adaptadores de plataforma |
| [`docs/`](docs/) | Documentos de orientação: Design Context e Design Ops. Explicam e justificam, não governam |
| [`AGENTS.md`](AGENTS.md) | Instrução única para agentes (porta de entrada) |

## Estrutura

```text
design-context-blueprint/
├── AGENTS.md                  # instrução canônica para agentes (CLAUDE.md só aponta para cá)
├── README.md
├── CHANGELOG.md
├── llms.txt                   # gerado: índice da base para LLMs
├── docs/                      # documentos de orientação (não governam)
├── brands/
│   ├── _shared/               # regras comuns a todas as marcas
│   └── <marca>/               # brand.md, voice.md, visual-identity.md, tokens/, assets/, DESIGN.md (gerado)
├── concept/                   # visão: orienta o DS, não é fonte para produto
│   ├── vision.md
│   ├── look-and-feel.md
│   ├── references/
│   ├── flows/                 # 5 a 10 fluxos-chave
│   └── handoff.md             # adotado, adaptado ou descartado no DS
├── guidelines/                # regras para qualquer marca e produto
│   ├── principles.md
│   ├── accessibility.md
│   ├── usability.md
│   ├── content.md
│   └── states/                # user.md, system.md, agentic.md
├── system/
│   ├── tokens/                # semantic, component, resolver (marca × modo)
│   ├── foundations/           # color, typography, spacing, shape, elevation, motion, grid
│   ├── components/<Componente>/<Componente>.spec.md
│   ├── patterns/
│   ├── mural/                 # composição oficial: _shared/ + exceções por tema
│   └── templates/
├── product/                   # ecosystem.md, personas/, journeys/, flows/
├── decisions/                 # DEC-NNN
├── ops/                       # processo de Design Ops
├── skills/
├── mcp/
└── _meta/
    ├── templates/             # um template por tipo de registro e de proposta
    ├── schemas/               # front matter obrigatório
    ├── governance/owners.yaml # donos por pasta, agnóstico de plataforma
    ├── adapters/              # como ligar a base a GitHub, GitLab, Bitbucket
    └── glossary.md
```

Cada pasta tem um `README.md` explicando por que ela existe, o que entra, o que não entra e quem é dono.

## Registros

Cada decisão é um **registro canônico**: um arquivo que diz o que vale hoje, por quê, quem é dono e como verificar. Três regras de escrita:

- **Tokens são normativos, prosa é racional.** O valor exato fica em token DTCG; o porquê fica em Markdown ao lado.
- **Cada regra declara sua força:** MUST, MUST NOT, SHOULD, SHOULD NOT, com exemplo e contraexemplo.
- **O registro descreve o sistema, não o projeto:** presente do indicativo, sem histórico, pesquisa ou status.

Front matter mínimo (schema em [`_meta/schemas/`](_meta/schemas/), templates em [`_meta/templates/`](_meta/templates/)):

```yaml
---
kind: brand | concept | principle | foundation | component | pattern | decision | process | ...
id: guidelines:XP3
authority: draft | current | archived
owners: [<pessoa-ou-time>]
approved_by: null
approved_at: null
applies_to: [brand:<marca>]   # ou all
references: [system:foundations/color, brand:<marca>/voice]
superseded_by: null
---
```

## Regras de governança

1. **Só `current` governa.** Agentes e revisores ignoram `draft` e `archived`.
2. **Donos por camada**, declarados em [`_meta/governance/owners.yaml`](_meta/governance/owners.yaml). Mudar um registro `current` exige aprovação de dono.
3. **Dependência numa direção só:** Marca → Concept → Guidelines → Design System → Produto. Única exceção: `concept/handoff.md`.
4. **Fonte única, saídas geradas:** `DESIGN.md` por marca, `llms.txt`, índice do `AGENTS.md` e respostas do MCP são gerados a partir dos registros. Ninguém edita saída gerada à mão.
5. **Validação automática** de schema, links, DTCG e contraste (a implementar; ver abaixo).
6. **Pesquisa fora do registro:** comparações e alternativas vão para `decisions/`.

O **como** (fluxo de proposta, revisão e promoção, portão para agentes, rituais) está em [`ops/`](ops/), detalhado no documento [Design Ops para Design Agêntico](docs/design-ops.md).

## Estado da v0

- Mudanças entram direto na branch principal, sem proposta formal.
- Donos ainda não definidos: `owners.yaml` tem placeholders.
- Sem automação: validação manual e saídas geradas como placeholders.
- Integração com a plataforma Git (arquivo de donos, templates de proposta) fica para quando a plataforma estiver definida; o caminho está em [`_meta/adapters/`](_meta/adapters/).

## Como criar um registro

1. Copie o template do tipo certo em [`_meta/templates/`](_meta/templates/).
2. Preencha o front matter com `authority: draft`.
3. Escreva no presente, com regras MUST/SHOULD, exemplo e contraexemplo.
4. Se a mudança atravessa camadas, acompanhe com um registro em [`decisions/`](decisions/).

## Versionamento

[SemVer](https://semver.org/lang/pt-BR/) aplicado à base. Em 0.x as regras ainda podem mudar; mudança de regra sobe o MINOR, correção de redação sobe o PATCH. A 1.0.0 marca o primeiro uso em um produto real. Histórico em [CHANGELOG.md](CHANGELOG.md).
