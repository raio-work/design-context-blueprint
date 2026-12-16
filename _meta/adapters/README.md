# _meta/adapters/

## Por que existe

O Design Context é um conjunto de arquivos num repositório Git, e precisa funcionar em qualquer serviço: GitHub, GitLab, Bitbucket, Azure DevOps ou um servidor próprio. Por isso o núcleo da base não tem nenhum arquivo específico de plataforma. Esta pasta explica como **ligar** a base a uma plataforma quando ela estiver escolhida, sem mudar o núcleo.

## O que é núcleo e o que é adaptador

| Núcleo (agnóstico, vive em `_meta/`) | Adaptador (específico, gerado ou copiado na raiz) |
| --- | --- |
| `governance/owners.yaml` | Arquivo de donos da plataforma |
| `templates/change-proposal.md` | Template de PR / MR |
| `templates/gap-report.md`, `templates/exploration-brief.md` | Templates de issue |
| Regras de validação (schema, DTCG, links) | Pipeline de CI da plataforma |

## Mapeamento por plataforma

| Plataforma | Donos | Template de proposta | Templates de issue | CI |
| --- | --- | --- | --- | --- |
| GitHub | `.github/CODEOWNERS` | `.github/pull_request_template.md` | `.github/ISSUE_TEMPLATE/` | `.github/workflows/` |
| GitLab | `CODEOWNERS` na raiz, em `docs/` ou em `.gitlab/` | `.gitlab/merge_request_templates/` | `.gitlab/issue_templates/` | `.gitlab-ci.yml` |
| Bitbucket | Regras de revisores padrão da plataforma | Descrição padrão de PR nas configurações | — | `bitbucket-pipelines.yml` |

Confira a documentação da plataforma escolhida no momento da integração, porque caminhos e recursos mudam.

## Regras

- O adaptador é **derivado**: mudanças de dono ou de template acontecem no núcleo e são replicadas no adaptador.
- Ninguém cria regra de governança só no adaptador.
- Na v0 nenhum adaptador está ativo.
