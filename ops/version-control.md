---
kind: process
id: ops:version-control
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: [ops:principles]
superseded_by: null
---

# Controle de versão como fonte da verdade de design

O repositório Git guarda a verdade de design: este repositório para as decisões e os repositórios de produto para a construção. A plataforma que hospeda o Git (GitHub, GitLab, Bitbucket ou outra) não muda as regras abaixo; como ligar a base a cada uma está em [`_meta/adapters/`](../_meta/adapters/).

## Papéis

| Papel | Conta na plataforma Git | Onde trabalha | Como entrega | Quem revisa |
| --- | --- | --- | --- | --- |
| Dono de decisão (Marca, Concept, Guidelines, DS) | Sim, com chave SSH e token próprios | Este repositório | Branch + proposta de mudança; revisa propostas da sua camada | Outro dono da camada ou das afetadas |
| Designer em design to code | Não precisa | Ferramenta visual conectada | Artefato; processo agêntico abre a proposta com crédito ao designer | Responsável pelo código do produto |
| Designer em design in code | Sim | Repositório do produto | Branch em seu nome; proposta de mudança | Responsável pelo código do produto |
| Responsável pelo código do produto | Sim | Repositório do produto | Revisa e aprova | — |

## Convenções

- **Branch:** `<usuario>/<assunto>-<descricao-curta>` (ex.: `ana-souza/checkout-confirmacao-pix`).
- **Proposta pequena e explicada:** o que muda, a pergunta, link da evidência, passagem pelo portão. Template: [`_meta/templates/change-proposal.md`](../_meta/templates/change-proposal.md).
- **Donos:** fonte única em [`_meta/governance/owners.yaml`](../_meta/governance/owners.yaml). A partir da v1, a branch principal é protegida e exige aprovação deles, usando o mecanismo da plataforma escolhida.

> v0: mudanças direto na branch principal, sem proposta obrigatória.

## Credenciais

- Uma chave SSH Ed25519 por pessoa e por máquina.
- Tokens de acesso com escopo mínimo e data de expiração, limitados aos repositórios necessários.
- Autenticação em dois fatores obrigatória na organização.
- Token e chave nunca são compartilhados, colados em prompt de agente ou commitados.
