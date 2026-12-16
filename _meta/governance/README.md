# _meta/governance/

## Por que existe

A regra "mudar um registro `current` exige aprovação de dono" precisa de uma lista de donos que não dependa de nenhuma plataforma Git. `owners.yaml` é essa fonte única. Cada plataforma tem seu mecanismo (arquivo `CODEOWNERS` no GitHub e no GitLab, regras de revisão no Bitbucket); esses arquivos, quando existirem, são **derivados** daqui. Ver [`../adapters/`](../adapters/).

## Regras

- A regra mais específica (caminho mais longo) vence.
- Donos são times ou papéis, não pessoas soltas, para não depender de quem está no time hoje.
- Na v0, todos os donos são placeholders (`<a-definir>`).
