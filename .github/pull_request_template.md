<!--
Template padrão. Para propostas de Marca/Experiência/DS use ?template=proposta-de-contexto.md
Para mudanças de processo use ?template=processo-ops.md
-->

## O que muda

<!-- Uma frase. Uma decisão por PR. -->

## Por quê

<!-- A pergunta ou o problema que motivou. -->

## Camadas afetadas

- [ ] Marca (`brands/`)
- [ ] Experiência (`experience/`)
- [ ] Design System (`system/`)
- [ ] Produto (`product/`)
- [ ] Ops / meta (`ops/`, `_meta/`, `.github/`, `AGENTS.md`)

## Checklist

- [ ] Registros novos ou alterados usam um template de `_meta/templates/`
- [ ] Front matter completo e válido contra `_meta/schemas/record.schema.json`
- [ ] Nenhuma saída gerada foi editada à mão (`llms.txt`, `DESIGN.md`)
- [ ] Dependência entre camadas respeitada (Marca → Experiência → DS → Produto)
- [ ] `CHANGELOG.md` atualizado se algum registro virou `current`
