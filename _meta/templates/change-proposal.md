<!--
Template de proposta de mudança no Design Context (trilha 1, ver ops/tracks/context.md).
Agnóstico de plataforma: use como descrição de PR, MR ou do que a plataforma Git chamar.
-->

# Proposta: <título>

## O que passa a valer

<!-- Uma ou duas frases. Uma decisão por proposta. -->

## Gatilho

- [ ] Exploração de produto bateu no portão do AGENTS.md (link):
- [ ] Relatório de lacuna (link):
- [ ] Pesquisa, dado de uso ou auditoria (link):
- [ ] Nova marca, rebrand ou novo produto
- [ ] Mudança de processo (`ops/`)

## Camadas afetadas

- [ ] Marca (`brands/`)
- [ ] Concept (`concept/`)
- [ ] Guidelines (`guidelines/`)
- [ ] Design System (`system/`)
- [ ] Produto (`product/`)
- [ ] Governança (`decisions/`, `ops/`, `_meta/`, `AGENTS.md`)

## Registros e tokens

| Registro / token | Ação (novo, alterado, arquivado) | Authority nesta proposta |
| --- | --- | --- |
| | | draft |

## Registro de decisão

- [ ] Não atravessa camadas
- [ ] `decisions/DEC-NNN-...md` incluído

## Evidência

<!-- Links do estudo (direções exploradas), testes, dados. Nada aqui governa. -->

## Checklist

- [ ] Registros partem de um template de `_meta/templates/`
- [ ] Front matter válido contra `_meta/schemas/record.schema.json`
- [ ] Nenhuma saída gerada editada à mão (`llms.txt`, `DESIGN.md`)
- [ ] Dependência entre camadas respeitada
- [ ] Donos das camadas afetadas (ver `_meta/governance/owners.yaml`) chamados para revisar

## Promoção (após aprovação)

- [ ] Registros passam a `current`; substituídos a `archived` com `superseded_by`
- [ ] `CHANGELOG.md` atualizado
