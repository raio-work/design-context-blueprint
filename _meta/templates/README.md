# _meta/templates/

## Por que existe

Para que todo registro de um mesmo tipo tenha a mesma forma. Isso ajuda pessoas a não esquecer nada e permite que agentes e o futuro MCP leiam qualquer registro do mesmo jeito.

## Templates

| Template | Tipo (`kind`) | Onde o registro vai morar |
| --- | --- | --- |
| `record.md` | qualquer | Ponto de partida genérico |
| `brand/` (pasta) | `brand` | `brands/<marca>/` |
| `concept-flow.md` | `concept` | `concept/flows/` |
| `principle.md` | `principle` | `guidelines/` |
| `foundation.md` | `foundation` | `system/foundations/` |
| `component.spec.md` | `component` | `system/components/<Componente>/` |
| `pattern.md` | `pattern` / `template` | `system/patterns/`, `system/templates/`, `system/mural/` |
| `journey.md` | `journey` | `product/journeys/` |
| `persona.md` | `persona` | `product/personas/` |
| `decision.md` | `decision` | `decisions/` |
| `ops-decision.md` | `decision` | `ops/decisions/` |
| `process.md` | `process` | `ops/` |
| `SKILL.md` | (Agent Skill) | `skills/<nome>/` |

### Templates de processo (agnósticos de plataforma)

| Template | Para quê |
| --- | --- |
| `change-proposal.md` | Proposta de mudança no Design Context (descrição de PR/MR) |
| `gap-report.md` | Relatório de lacuna |
| `design-brief.md` | Design brief: o que se sabe, hipóteses e métricas (por que e o que testar) |
| `exploration-brief.md` | Brief de exploração de jornada (como explorar) |

Para usar os templates de processo como templates nativos de uma plataforma Git, veja [`../adapters/`](../adapters/). Tokens seguem DTCG e têm exemplo em `brand/tokens/`.

## Como usar

1. Copie o template para o destino e renomeie.
2. Troque tudo o que está entre `<>`.
3. Comece com `authority: draft`.
4. Apague os comentários `<!-- -->` de orientação quando terminar.

## Regras de escrita (valem para todos)

- Presente do indicativo. Descreva o sistema, não o projeto.
- Regras com força: **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**.
- Toda regra com exemplo e contraexemplo.
- Valores sempre por token, nunca crus.
- Sem histórico, pesquisa ou status no corpo. Isso vai em `decisions/`.
