# system/foundations/

## Por que existe

Tokens dizem **qual** valor usar; fundamentos dizem **como e quando** usar cada família de tokens. Um agente que só tem tokens escolhe `color.action.primary` para tudo que é clicável; com o fundamento de cor, ele sabe que só existe uma ação primária por tela.

## O que entra

Um registro `kind: foundation` por família: `color.md`, `typography.md`, `spacing.md`, `shape.md`, `elevation.md`, `motion.md`, `grid.md`. Cada um referencia os tokens que governa e os registros de concept e guidelines de onde vem.

## Regras

- MUST referenciar tokens pelo nome, nunca por valor.
- SHOULD trazer regras MUST/SHOULD com exemplo e contraexemplo.
