---
kind: process
id: ops:github
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: []
superseded_by: null
---

# GitHub como fonte da verdade de design

## Papéis

| Papel | Conta | Onde trabalha | Como entrega | Quem revisa |
| --- | --- | --- | --- | --- |
| Dono de decisão (Marca, Experiência, DS) | Sim, com SSH e token próprios | Este repositório | Branch + PR; revisa PRs da sua camada | Outro dono da camada ou das afetadas |
| Designer em design to code | Não precisa | Ferramenta visual conectada | Artefato; processo agêntico abre o PR com crédito | Responsável pelo código do produto |
| Designer em design in code | Sim | Repositório do produto | Branch em seu nome; PR | Responsável pelo código do produto |
| Responsável pelo código do produto | Sim | Repositório do produto | Revisa e aprova | — |

## Convenções

- **Branch:** `<usuario-github>/<assunto>-<descricao-curta>` (ex.: `ana-souza/checkout-confirmacao-pix`).
- **PR pequeno e explicado:** o que muda, a pergunta, link da evidência, passagem pelo portão.
- **CODEOWNERS nativo** com times `<org>/design-owners-<camada>`, e proteção da `main` exigindo aprovação deles (a partir da v1).

> v0: commits direto na `main`, sem PR obrigatório.

## Credenciais

- Uma chave SSH Ed25519 por pessoa e por máquina.
- Tokens fine-grained, com expiração, limitados aos repositórios necessários.
- 2FA obrigatório na organização.
- Token e chave nunca são compartilhados, colados em prompt ou commitados.
