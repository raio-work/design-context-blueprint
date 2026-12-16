# system/templates/

## Por que existe

Templates de interface descrevem composições de página e de bloco já aprovadas (ex.: página de listagem, página de detalhe, tela de autenticação), para que produtos comecem de uma estrutura validada em vez de compor do zero.

> Não confundir com `_meta/templates/`, que guarda templates de **registro** (arquivos para copiar).

## O que entra

Um registro `kind: template` por composição, com regiões, componentes e padrões usados, e regras de adaptação. Na v0 não há template de registro específico; use [`_meta/templates/pattern.md`](../../_meta/templates/pattern.md) trocando `kind` para `template`.
