# Agent-Ready Design Context

Dec 16, 2026 · @Alexander Arrebola

> **Documento de orientação, não registro.** Este doc explica e justifica a base, mas não governa: só registros com `authority: current` governam. Fonte oficial a partir da v0.1.2 do blueprint: este arquivo. Ver [docs/README.md](README.md).

## Versão

**v0.2.0** · cinco camadas, com Concept, Guidelines e Mural. Documento par: [Design Ops para Design Agêntico](design-ops.md), que define como o time estuda, propõe e aprova mudanças neste contexto e como o produto é construído a partir dele.

Versionamento: [SemVer](https://semver.org/lang/pt-BR/) aplicado ao texto. Em 0.x as regras ainda podem mudar; mudança de regra sobe o MINOR, correção de redação sobe o PATCH.

| Versão | Data | Mudança |
| --- | --- | --- |
| 0.2.0 | 17/12/2026 | Experiência se divide em Concept e Guidelines; o Design System ganha o Mural. Ver [DEC-001](../decisions/DEC-001-concept-guidelines-mural.md) |
| 0.1.0 | 16/12/2026 | Primeira versão: assets por camada, nome da base, arquitetura e governança no GitHub, pasta ops/ para o processo de Design Ops |

## Compromisso do projeto

> "Estruturar as decisões e assets de design de uma marca (ou multi-marcas) e seu ecossistema de produtos, do conceito à entrega do Design System para a camada consumidora, por meio de uma estrutura de instruções semânticas que eliminem a necessidade de uma ferramenta de protótipo e permita que a construção, seja em qual estágio for, de forma agêntica (design in code via MCP, Agent, Skill, LLM)."

Tudo abaixo é avaliado contra esse compromisso: cada decisão de design precisa existir como texto versionado, legível por pessoas e por agentes, e não como um arquivo de ferramenta de protótipo.

## Resumo

1. **Assets a agentificar:** cinco camadas, em ordem de dependência: Marca → Concept (visão + look & feel) → Guidelines (princípios, acessibilidade, usabilidade) → Design System (tokens, fundamentos, componentes, padrões, mural) → Produto e jornadas. Cada decisão vira um registro em Markdown com metadados (id, dono, status de autoridade, referências), e os valores exatos viram tokens no formato DTCG.
2. **Nome:** o mercado ainda não tem um nome único. Os termos mais frequentes em 2026 são **design context** (Atlassian, Figma, DESIGN.md) e **AI-ready / agent-ready design system** (Meta Astryx, Smashing). "Brain", "Harness" e "Canonicals" não aparecem como prática de mercado. Recomendação: chamar a base de **Design Context** (Contexto de Design) e manter Design System como uma das camadas.
3. **Arquitetura:** começar com **um monorepo de conhecimento**, com registros tipados, status draft / current / archived, donos por pasta (CODEOWNERS) e saídas geradas para agentes (AGENTS.md, DESIGN.md por marca, llms.txt, MCP, Skills). Separar repositórios só quando dono, visibilidade ou ciclo de release divergirem. É o modelo do Astryx.

## 1. Assets a agentificar

Agentificar significa transformar cada decisão em um **registro canônico**: um arquivo de texto que diz o que vale hoje, por quê, quem é dono e como verificar. As referências convergem em três regras de escrita:

- **Tokens são normativos, prosa é racional.** O valor exato fica em dado estruturado (DTCG JSON ou YAML) e o porquê fica em prosa ao lado ([spec do DESIGN.md](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md), [Zurb Radar](https://radar.zurb.com/article/your-brand-now-has-a-second-reader-and-it-cant-see-figma)).
- **Cada regra declara sua força:** MUST, MUST NOT, SHOULD, SHOULD NOT, mais combinações proibidas e teclas nomeadas ([Smashing, dez/2026](https://smashingmagazine.com/2026/12/how-make-design-system-documentation-ai-ready/)).
- **O registro descreve o sistema, não o projeto:** presente do indicativo, sem histórico, pesquisa ou status. Pesquisa e alternativas ficam fora do registro ([rubrica de escrita do Astryx](https://github.com/meta/astryx/blob/main/docs/contributing/spec-writing.md)).

### Camada 1. Marca (uma por marca)

| Asset | O que registrar | Formato |
| --- | --- | --- |
| Plataforma de marca | Propósito, posicionamento, promessa, público, atributos de personalidade | Markdown |
| Identidade verbal | Tom de voz por contexto, vocabulário próprio e proibido, exemplos certo e errado | Markdown + Skill de tom de voz |
| Identidade visual | Regras de logo, paleta, tipografia de marca, iconografia, ilustração, fotografia, com do e don't | Markdown + assets com texto alternativo |
| Tokens primitivos de marca | Valores crus: cores, famílias tipográficas, raios assinatura | DTCG JSON |

### Camada 2. Concept (a visão)

Vem antes do Design System e orienta a construção dele. Não contempla regra de negócio, fluxo completo nem tela final, e nunca é fonte para construir produto.

| Asset | O que registrar | Formato |
| --- | --- | --- |
| Visão | Desafios, aprendizados do Discovery e como a experiência pode vir a ser | Markdown |
| Look & feel | Densidade, hierarquia, contraste, forma, elevação, personalidade de motion, variações por marca e tema | Markdown + referências visuais descritas |
| Fluxos-chave | De 5 a 10 fluxos que exploram navegação, hierarquia, tipos de jornada e interação | Markdown + imagens descritas |
| Passagem para o DS | O que foi adotado, adaptado ou descartado, e por quê | Markdown |

### Camada 3. Guidelines (as regras)

Só o que não muda quando mudam a marca ou o produto.

| Asset | O que registrar | Formato |
| --- | --- | --- |
| Princípios da experiência digital | Cada princípio com id (XP1, XP2...), enunciado testável em MUST ou SHOULD, exemplo e contraexemplo | Markdown |
| Acessibilidade como intenção | O que precisa ser percebido em cada estado, além do mínimo técnico | Markdown |
| Usabilidade | Orientação, controle, prevenção de erro, interrupção | Markdown |
| Conteúdo e UX writing | Regras universais de mensagens, erros, estados vazios, confirmações | Markdown |
| Estados | Do usuário, do sistema e do agente (pensando, transmitindo, executando ferramenta) | Markdown |

O Astryx tem um exemplo próximo dessas duas camadas, reunidas em uma só: a pasta [docs/design](https://github.com/meta/astryx/blob/main/docs/design/README.md) guarda a intenção visual e de interação, de dono humano (hierarquia espacial, tipografia, cor, motion, iconografia), e separa estados em três registros: do usuário, do sistema e agênticos.

### Camada 4. Design System

| Asset | O que registrar | Formato |
| --- | --- | --- |
| Tokens semânticos e de componente | Primitivo → semântico por papel (color.action.primary) → componente; modos claro e escuro; tema por marca | DTCG 2025.10 (Format + Resolver) |
| Fundamentos | Cor, tipografia, espaço, forma, elevação, motion, grid | Markdown que referencia tokens |
| Componentes | Intenção, anatomia, estados, variações permitidas e proibidas, teclado, acessibilidade, API | Markdown por componente + código |
| Famílias e padrões | Contratos entre componentes irmãos; fluxos como confirmação destrutiva, formulário, busca | Markdown |
| Templates | Composição de página e de bloco | Markdown + código |
| Mural | Referência oficial de composição: navegação, intervenção, tipos de jornada, feedbacks e os fluxos-chave refeitos com o DS. Base comum, com exceções por tema | Markdown |

### Camada 5. Produto e jornadas (fase seguinte)

Mapa do ecossistema de produtos, personas, jornadas e fluxos como especificações, mais um glossário que dá nome único a cada conceito. É o que leva o "do conceito à exploração de jornadas" do compromisso para dentro do código.

### Transversal. Governança do conhecimento

Templates e schemas por tipo de registro, registros de decisão para mudanças entre camadas, e um AGENTS.md como instrução única para agentes.

## 2. Nome da base

Não existe um nome consolidado no mercado. Os termos encontrados, do mais ao menos frequente:

| Termo | Quem usa | Sentido |
| --- | --- | --- |
| **Design context**, "portable design context", "context engine" | [Atlassian](https://www.atlassian.com/blog/how-we-build/atlassians-design-md-is-here-what-we-learned-testing-portable-design-context-in-practice), [Figma (LLM context design)](https://www.figma.com/resource-library/llm-context-design/), ecossistema DESIGN.md | O conjunto de decisões de design entregue ao agente como contexto |
| **AI-ready / agent-ready design system** | [Meta Astryx](https://astryx.atmeta.com/blog/introducing-astryx) ("AI fluent", "AI-operable"), [InfoQ](https://www.infoq.com/news/2026/09/meta-astryx-design-system/), [Smashing](https://smashingmagazine.com/2026/12/how-make-design-system-documentation-ai-ready/) | Adjetivo para um DS que agentes conseguem operar |
| **Source of truth** | [Spec do DESIGN.md](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md) e quase todas as fontes | Princípio, não nome de produto |
| **Knowledge records**, "knowledge map" | [Astryx docs](https://github.com/meta/astryx/blob/main/docs/README.md) | Nome interno da base de registros |

Sobre as opções levantadas:

- **Experience Harness:** no vocabulário de agentes, "harness" é o ambiente de execução em volta do modelo (ferramentas, laço, permissões), não uma base de conhecimento. O termo criaria confusão.
- **Brain Design:** não encontrei uso de mercado. Funciona como metáfora interna, não como prática.
- **Canonicals Design System:** "canônico" descreve bem o status de cada registro (o Astryx fala em "canonical owner"), mas como nome confunde a base inteira com o DS, que é só uma camada dela.

**Recomendação:** **Design Context** (Contexto de Design) para a base inteira, com as camadas Brand, Concept, Guidelines, Design System e Product dentro dela. É o termo de Atlassian, Figma e Google, descreve o que a base faz e não prende a base a um formato. Um nome proprietário pode vir por cima, como Astryx é para a Meta.

## 3. Como o Astryx organiza as decisões

O Astryx guarda todas as decisões públicas em um único monorepo, como registros tipados com status de autoridade. Lançado em beta em junho de 2026, licença MIT, React 19 + StyleX, mais de 150 componentes e sete temas públicos ([anúncio](https://astryx.atmeta.com/blog/introducing-astryx), [repositório](https://github.com/meta/astryx)).

- **Estrutura do repo:** `packages/` (core, cli, build, themes), `apps/` (docsite, Storybook), `docs/` (conhecimento), `internal/` (testes, lint, vibe tests) e pastas para agentes (`.claude/`, `.claude-plugin/`, `.agents/plugins`, `plugins/astryx`).
- **docs/ é um mapa de conhecimento tipado** ([docs/README.md](https://github.com/meta/astryx/blob/main/docs/README.md)): `architecture/` (sistema e invariantes), `design/` (intenção visual de dono humano), `themes/`, `families/` (contratos entre componentes), `specs/` (mudanças relevantes e suas decisões), `specs/components/<Componente>/` (um contrato por componente, espelhando a pasta do código), `templates/knowledge/` e `schemas/knowledge/`.
- **Cada registro tem front matter** com `kind`, `id`, `authority`, `approved_by`, `owners`, `review_triggers`, `verified_by` (testes que provam o registro) e referências a outros registros.
- **Autoridade explícita:** `draft` não governa, `current` governa implementação e revisão, `archived` traz motivo e substituto. Aprovação nunca é inferida de código mesclado ou de silêncio ([AGENTS.md](https://github.com/meta/astryx/blob/main/AGENTS.md)).
- **Dois grupos de donos:** `.github/ENGOWNERS` e `.github/DESIGNOWNERS`. Registros de design e de tema aceitam aprovação de DESIGNOWNERS; o PR espera um gate até um dono aprovar com review ou `/approve-spec <sha>`.
- **Temas como pacote:** cada tema tem um contrato ao lado do código, como [butter.spec.md](https://github.com/meta/astryx/blob/main/packages/themes/butter/butter.spec.md), com intenção, herança da base e testes de paleta e contraste. O sistema controla comportamento, acessibilidade e qualidade; o tema controla a aparência via tokens ([wiki de arquitetura](https://github.com/meta/astryx/wiki/System-Architecture)).
- **Superfície para agentes:** AGENTS.md é a instrução canônica e neutra de ferramenta (CLAUDE.md não duplica). A CLI injeta um índice compacto de componentes no AGENTS.md do projeto consumidor, `astryx docs --dense` dá saída econômica em tokens, `gap-report` deixa agentes reportarem lacunas, e vibe tests medem quanto o AGENTS.md ajuda um LLM a gerar código correto. [InfoQ](https://www.infoq.com/news/2026/09/meta-astryx-design-system/) e [Better Stack](https://betterstack.com/community/guides/ai/astryx-meta-design-system/) citam um servidor MCP, que não está no README.

**A marca vem de outro repositório?** No material público, não. Tudo o que o Astryx publica vive em um repo só. Ele é neutro de marca: marca aparece como tema (tokens + contrato de tema), sem camada pública de princípios de marca. Não há fonte pública sobre como as marcas de produto da Meta alimentam o Astryx internamente, e o próprio AGENTS.md proíbe publicar contexto interno da Meta. Por isso não dá para afirmar que exista um repo de marca separado.

## 4. Outras referências agênticas sem Figma como fonte

O padrão que emerge em 2026 combina quatro peças abertas: tokens DTCG, registros em Markdown, AGENTS.md como porta de entrada e MCP ou Skills para carregar só o necessário.

| Referência | O que é | Por que importa aqui |
| --- | --- | --- |
| [DESIGN.md (Google Labs, Stitch)](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md) | Um Markdown com tokens em YAML e prosa em dez seções (Overview, Colors, Typography, Layout, Elevation, Shapes, Motion, Voice, Components, Do's and Don'ts). Spec alpha, inspirada no DTCG ([anúncio](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/)) | Formato portátil de identidade por marca, bom para protótipo e ferramentas como Stitch |
| [DESIGN.md da Atlassian](https://www.atlassian.com/blog/how-we-build/atlassians-design-md-is-here-what-we-learned-testing-portable-design-context-in-practice) | Teste público comparando DESIGN.md (cerca de 19,8 mil tokens) com MCP e Skills ([llms.txt](https://atlassian.design/llms.txt)) | DESIGN.md é um snapshot portátil; em produção, MCP e Skills carregam só o necessário e gastaram menos tokens no teste |
| [AGENTS.md](https://openai.com/index/agentic-ai-foundation/) | Arquivo de instruções para agentes, mais de 60 mil projetos, doado à Agentic AI Foundation (Linux Foundation) | Porta de entrada padrão de qualquer repo; aceita AGENTS.md aninhado por pasta |
| [DTCG 2025.10](https://www.designtokens.org/tr/2025.10/) | Primeira versão estável do formato de tokens: Format, Resolver e Color ([anúncio W3C](https://w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/)) | Padrão para tokens multi-marca e multi-tema sem depender de ferramenta |
| [Agent Skills](https://agentskills.io/) | Padrão aberto de SKILL.md, instrução carregada sob demanda | Tarefas de design: aplicar tom de voz, gerar tela, revisar acessibilidade |
| [shadcn MCP](https://ui.shadcn.com/docs/mcp) | Registry de componentes servido por MCP | Componentes como código-fonte distribuível e consultável por agentes |
| [WordPress design-system-mcp](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-design-system-mcp/) | MCP que expõe componentes, exemplos, tokens e padrões | Exemplo de como servir uma base existente por MCP |
| llms.txt em DS: [Cloudscape](https://cloudscape.design/gen-ai/ai-tools/llms-txt-files/), [CMS](https://design.cms.gov/using-ai/llms-txt/), [Nord](https://nordhealth.design/ai/llms-txt), [Serendie](https://serendie.design/en/get-started/ai-agent/llms-txt) | Índice em texto da documentação para LLMs | Saída barata de gerar a partir dos registros |
| [DSDS](https://designsystemdocspec.org/) | Schema de documentação de DS, agora em [grupo da W3C](https://www.w3.org/groups/cg/designsystemdocs/) | Candidato a schema dos registros de componente |

## 5. Arquitetura e governança recomendadas

Recomendação: um monorepo de conhecimento, chamado aqui de `design-context`, com governança por pasta.

### Um repositório ou vários

Comece com um só, por três razões:

- O agente precisa enxergar as relações (princípio → token → componente) num mesmo grafo, e referências entre repositórios quebram com facilidade.
- O Astryx, a referência mais madura, faz assim e resolve multi-tema com pacotes dentro do mesmo repo.
- CODEOWNERS por pasta dá a mesma separação de responsabilidade que repositórios separados, sem o custo de sincronização.

Separe só quando aparecer um destes casos: dono externo (uma agência de marca com acesso próprio), visibilidade diferente (uma marca confidencial) ou ciclo de release independente. Aí o repo separado publica um pacote versionado (tokens + registros) que o central consome. O código de componentes pode ir para um repo próprio que depende do repo de conhecimento.

### Estrutura de pastas

```text
design-context/
├── AGENTS.md                  # instrução canônica para agentes (CLAUDE.md só aponta para cá)
├── README.md
├── llms.txt                   # gerado: índice da base para LLMs
├── .github/
│   ├── CODEOWNERS             # dono por pasta
│   ├── PULL_REQUEST_TEMPLATE/
│   └── workflows/             # lint de registros, DTCG, contraste, build das saídas
├── brands/
│   ├── _shared/
│   └── <marca>/
│       ├── brand.md           # propósito, posicionamento, personalidade
│       ├── voice.md           # tom de voz e identidade verbal
│       ├── visual-identity.md # logo, cor, tipo, iconografia, imagem
│       ├── tokens/primitives.tokens.json
│       ├── assets/            # referências normativas com alt text
│       └── DESIGN.md          # gerado: snapshot portátil da marca
├── concept/                   # visão: orienta o DS, não é fonte para produto
│   ├── vision.md
│   ├── look-and-feel.md
│   ├── references/
│   ├── flows/                 # 5 a 10 fluxos-chave
│   └── handoff.md             # adotado, adaptado ou descartado no DS
├── guidelines/                # regras para qualquer marca e produto
│   ├── principles.md          # XP1..XPn, testáveis
│   ├── accessibility.md
│   ├── usability.md
│   ├── content.md
│   └── states/                # user.md, system.md, agentic.md
├── system/
│   ├── tokens/                # semantic, component, resolver.json (marca × modo)
│   ├── foundations/           # color.md, typography.md, spacing.md, motion.md
│   ├── components/<Componente>/<Componente>.spec.md
│   ├── patterns/
│   ├── mural/                 # _shared/ + exceções por tema
│   └── templates/
├── product/                   # fase seguinte: ecossistema, personas, jornadas
├── decisions/                 # registros de decisão entre camadas
├── ops/                       # processo de Design Ops (dono: time de Design Ops)
├── skills/                    # Agent Skills: aplicar-marca, gerar-tela, revisar-a11y
├── mcp/                       # servidor MCP que serve registros e tokens
└── _meta/
    ├── templates/             # um template por tipo de registro
    ├── schemas/               # front matter obrigatório por tipo
    └── glossary.md
```

Front matter mínimo de cada registro, adaptado do Astryx:

```yaml
---
kind: brand | concept | principle | foundation | component | pattern | decision
id: guidelines:XP3
authority: draft | current | archived
owners: [<pessoa-ou-time>]
approved_by: null
approved_at: null
applies_to: [brand:<marca>]   # ou all
references: [system:color, brand:<marca>/voice]
superseded_by: null
---
```

### Regras de governança

1. **Só `current` governa.** Agentes e revisores ignoram `draft` e `archived`, e o AGENTS.md diz isso explicitamente.
2. **Donos por camada no CODEOWNERS:** marca (time de marca), concept, guidelines e sistema (design), tokens de componente e código (design + engenharia). Mudar um registro `current` exige aprovação de dono.
3. **Dependência numa direção só:** Marca → Concept → Guidelines → Design System → Produto. Uma camada referencia a de cima, nunca o contrário. Única exceção: `concept/handoff.md`, que aponta o destino de cada decisão.
4. **Fonte única, saídas geradas:** DESIGN.md por marca, llms.txt, índice do AGENTS.md e respostas do MCP são gerados em CI a partir dos registros e tokens. Ninguém edita saída gerada à mão.
5. **Validação em CI:** schema do front matter, links entre registros, DTCG válido, contraste WCAG e um teste com agente, no estilo dos vibe tests do Astryx, que mede se a base produz telas corretas.
6. **Pesquisa fora do registro:** comparações e benchmarks vão para `decisions/` ou para um doc à parte; o registro guarda só a conclusão.

## Fontes

- Meta Astryx: [anúncio](https://astryx.atmeta.com/blog/introducing-astryx), [repositório](https://github.com/meta/astryx), [AGENTS.md](https://github.com/meta/astryx/blob/main/AGENTS.md), [docs/README.md](https://github.com/meta/astryx/blob/main/docs/README.md), [docs/design](https://github.com/meta/astryx/blob/main/docs/design/README.md), [rubrica de escrita](https://github.com/meta/astryx/blob/main/docs/contributing/spec-writing.md), [butter.spec.md](https://github.com/meta/astryx/blob/main/packages/themes/butter/butter.spec.md), [wiki de arquitetura](https://github.com/meta/astryx/wiki/System-Architecture), [InfoQ](https://www.infoq.com/news/2026/09/meta-astryx-design-system/), [Better Stack](https://betterstack.com/community/guides/ai/astryx-meta-design-system/)
- DESIGN.md: [spec](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md), [Google](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/), [Atlassian](https://www.atlassian.com/blog/how-we-build/atlassians-design-md-is-here-what-we-learned-testing-portable-design-context-in-practice)
- Padrões: [DTCG 2025.10](https://www.designtokens.org/tr/2025.10/), [AGENTS.md e AAIF](https://openai.com/index/agentic-ai-foundation/), [Agent Skills](https://agentskills.io/), [DSDS](https://designsystemdocspec.org/)
- MCP e llms.txt: [shadcn MCP](https://ui.shadcn.com/docs/mcp), [WordPress design-system-mcp](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-design-system-mcp/), [Cloudscape](https://cloudscape.design/gen-ai/ai-tools/llms-txt-files/), [CMS](https://design.cms.gov/using-ai/llms-txt/)
- Artigos: [Smashing](https://smashingmagazine.com/2026/12/how-make-design-system-documentation-ai-ready/), [Figma, LLM context design](https://www.figma.com/resource-library/llm-context-design/), [Zurb Radar](https://radar.zurb.com/article/your-brand-now-has-a-second-reader-and-it-cant-see-figma), [Augment](https://www.augmentcode.com/blog/brand-guidelines-in-the-agent-era)
