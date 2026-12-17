# system/mural/

## Por que existe

O mural é a referência oficial de composição para projetar produto. Mostra como o Design System se combina em navegação, intervenção, tipos de jornada, feedbacks e estados, usando **só artefatos oficiais** (tokens, componentes, padrões).

| | Concept | Mural |
| --- | --- | --- |
| Quando existe | Antes do Design System | Depois do Design System |
| Do que é feito | Expressão visual, sem artefatos do DS | Só artefatos do DS |
| Para que serve | Construir o Design System | Projetar o produto |

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `_shared/` | Composições que valem para todos os temas |
| `_shared/flows/` | Os 5 a 10 fluxos-chave do concept, refeitos com o DS |
| `<tema>/` | Só o que muda na composição daquele tema, com o mesmo nome de arquivo de `_shared/` |

## Quando abrir uma pasta de tema

- MUST abrir só quando a **composição** muda: ordem, estrutura, navegação ou componente usado.
- MUST NOT abrir quando mudam só cor, tipografia, forma ou espaço: os tokens resolvem.
- MUST NOT abrir para claro e escuro: são modos, resolvidos em `system/tokens/`.
- O nome da pasta é o da marca em `brands/`, e os registros usam `applies_to: [brand:<marca>]`.
- Um registro de tema vence o de mesmo nome em `_shared/`. O que o tema não define vem de `_shared/`.

## O que não entra

- Regra que não muda com a marca ou o produto: vai em `guidelines/`.
- Fluxo real de produto, com regra de negócio: vai em `product/flows/`.
- Valor cru ou componente fora do Design System.

## Como criar um registro

Use [`_meta/templates/pattern.md`](../../_meta/templates/pattern.md), com `id: system:mural/_shared/<nome>` ou `system:mural/<tema>/<nome>`.
