# decisions/

## Por que existe

Registros do Design Context descrevem **o que vale hoje**, sem histórico nem pesquisa. Mas toda decisão relevante tem um porquê, alternativas descartadas e evidência, e esse conhecimento não pode se perder. Esta pasta guarda isso no formato de registro de decisão (ADR), aplicado a design ([Thoughtworks, Design system decision records](https://www.thoughtworks.com/en-us/radar/techniques/design-system-decision-records)).

## Quando escrever uma decisão

- MUST: quando a mudança atravessa duas camadas ou mais.
- SHOULD: quando houve alternativas reais descartadas, ou quando a decisão contraria uma prática comum.
- Decisões de processo (Design Ops) ficam em [`ops/decisions/`](../ops/decisions/) com prefixo `OPS-`.

## Formato

- Nome do arquivo: `DEC-NNN-titulo-curto.md` (numeração sequencial, nunca reutilizada).
- Template: [`_meta/templates/decision.md`](../_meta/templates/decision.md).
- Uma decisão nunca é apagada. Se mudar, a nova decisão a substitui e a antiga vira `archived` com `superseded_by`.

## Índice

| Id | Título | Status | Camadas |
| --- | --- | --- | --- |
| [DEC-001](DEC-001-concept-guidelines-mural.md) | Separar Experiência em Concept e Guidelines, e criar o Mural | draft | Concept, Guidelines, DS |
