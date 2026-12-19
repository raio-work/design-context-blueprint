# Changelog

Registra mudanças em registros `current` e na estrutura da base. Formato inspirado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), versionamento [SemVer](https://semver.org/lang/pt-BR/).

## [0.3.1] - 2026-12-19

### Adicionado

- `docs/token-mapping.md` (0.1.0): como uma decisão de design chega à lib de código. Passo a passo em Design para multimarcas, temas e modos, tradução para o Design Context e de-para para o shadcn/ui sem editar os componentes. Documento de orientação; não muda regra.
- `docs/README.md` lista o novo documento.

## [0.3.0] - 2026-12-17

A base orientava a produção de Design System e interface, mas não o que vem antes: entender o desafio. Esta versão traz orientações de discovery em `ops/` e skills de apoio. Nada aqui é etapa obrigatória.

### Adicionado

- `ops/framing.md`: como trazer o desafio de design e avaliar o que já se tem. Traz uma seção para as perguntas definidas com cada cliente.
- `ops/discovery.md`: por onde começar e qual investigação ajuda em qual lacuna.
- Template `design-brief.md`: compila o que se sabe em hipóteses, cada uma com a sua métrica.
- Skills `analisar-desafio`, `analisar-interface` e `montar-briefing-design`, as primeiras da base.
- `AGENTS.md`: quando falta clareza sobre o problema, o agente sugere as skills de discovery e segue, sem bloquear.

### Alterado

- `exploration-brief.md` aponta para o design brief. O design brief diz por que e o que testar; o de exploração diz como explorar.
- Convenção de nomes: skills em português, no formato verbo + objeto. Os demais arquivos e pastas continuam em inglês.
- `docs/design-ops.md` sobe para 0.1.3, com a seção sobre discovery.

## [0.2.0] - 2026-12-17

A camada Experiência misturava uma visão que orienta com regras que obrigam. Ela se divide em Concept e Guidelines, e o Design System ganha o Mural. Racional completo em [`decisions/DEC-001-concept-guidelines-mural.md`](decisions/DEC-001-concept-guidelines-mural.md).

### Adicionado

- `concept/`: visão da experiência, anterior ao Design System. Traz `vision.md`, `look-and-feel.md`, `references/`, `flows/` (5 a 10 fluxos-chave) e `handoff.md` (o que o DS adotou, adaptou ou descartou).
- `guidelines/`: regras que valem para qualquer marca e produto. Novo registro `usability.md`.
- `system/mural/`: referência oficial de composição, feita só com artefatos do DS. `_shared/` guarda navegação, intervenção, tipos de jornada, feedbacks e os fluxos-chave; uma pasta por tema guarda só o que muda na composição.
- Regra no `AGENTS.md`: o concept orienta a construção do DS e nunca é fonte para tela de produto, mesmo quando `current`.
- Tipo de registro `concept` no schema e template `concept-flow.md`.
- `DEC-001`, primeira decisão registrada.

### Alterado

- A base passa de quatro para cinco camadas: Marca → Concept → Guidelines → Design System → Produto.
- `principles.md`, `accessibility.md`, `content.md` e `states/` vão de `experience/` para `guidelines/`. `look-and-feel.md` vai para `concept/`.
- `content.md` fica restrito ao que é universal. Tom de voz continua em `brands/<marca>/voice.md`.
- Ids `experience:*` passam a `concept:*` ou `guidelines:*`.
- Donos: o papel `experiencia` se divide em `concept` e `guidelines`.
- `docs/design-context.md` sobe para 0.2.0 e `docs/design-ops.md` para 0.1.2, alinhados às cinco camadas.

### Removido

- `experience/`, substituída por `concept/` e `guidelines/`.

## [0.1.2] - 2026-12-16

### Adicionado

- `docs/` com os documentos completos Agent-Ready Design Context (v0.1.0) e Design Ops para Design Agêntico (v0.1.1). A partir daqui, os dois evoluem neste repositório.

### Alterado

- Links para os docs apontam para `docs/` em vez dos artifacts.

## [0.1.1] - 2026-12-16

### Alterado

- README reescrito a partir do doc oficial Agent-Ready Design Context: o repositório é o Design Context e Design Ops (`ops/`) é uma das partes da governança.
- Base agnóstica de plataforma Git: removida a pasta `.github/`.
- Donos passam a viver em `_meta/governance/owners.yaml`.
- Templates de proposta, lacuna e exploração movidos para `_meta/templates/`.
- `ops/github.md` vira `ops/version-control.md`.

### Adicionado

- `_meta/adapters/`: como ligar a base a GitHub, GitLab ou Bitbucket.

## [0.1.0] - 2026-12-16

### Adicionado

- Estrutura inicial do monorepo, seguindo o Agent-Ready Design Context v0.1.0 e o Design Ops v0.1.1.
- READMEs por pasta, templates de registro, schema de front matter, templates de PR e de issue, CODEOWNERS com placeholders.
- Processo de Design Ops em `ops/` como registros `draft`.
