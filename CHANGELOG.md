# Changelog

Registra mudanças em registros `current` e na estrutura da base. Formato inspirado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), versionamento [SemVer](https://semver.org/lang/pt-BR/).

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
