# product/ · Camada 5. Produto e jornadas

## Por que existe

O compromisso do projeto vai "do conceito à exploração de jornadas". Esta camada traz para dentro do código o que normalmente mora em boards e protótipos: o mapa do ecossistema de produtos, quem são as pessoas que usam, quais jornadas elas fazem e quais fluxos compõem cada jornada. Com isso, um agente consegue construir uma tela sabendo em que ponto da jornada ela está e para quem.

> **Fase seguinte.** Na v0 esta camada tem só a estrutura. Ela será preenchida depois de Marca, Concept, Guidelines e Design System.

## Estrutura

| Pasta / arquivo | Conteúdo | `kind` |
| --- | --- | --- |
| `ecosystem.md` | Mapa dos produtos da marca e como se relacionam | `product` |
| `personas/` | Uma persona por arquivo | `persona` |
| `journeys/` | Uma jornada por arquivo: etapas, objetivos, emoções, pontos de contato | `journey` |
| `flows/` | Fluxos como especificação: telas, estados, transições, regras | `flow` |

O vocabulário de produto (nome único para cada conceito) fica no glossário global: [`_meta/glossary.md`](../_meta/glossary.md).

## O que não entra

- Código de produto: fica no repositório de cada produto, que consome este contexto pelo AGENTS.md gerado, MCP ou Skills.
- Briefs e explorações em andamento: use o template [`_meta/templates/exploration-brief.md`](../_meta/templates/exploration-brief.md). Onde arquivar explorações é uma pendência da v0.2.0 do Design Ops.

## Regras

- Pode referenciar todas as camadas acima. Nenhuma camada referencia `product/`.
- MUST NOT usar `concept/` como fonte para construir tela. O ponto de partida de composição é `system/mural/`.
- Template de jornada: [`_meta/templates/journey.md`](../_meta/templates/journey.md).
