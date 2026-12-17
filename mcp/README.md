# mcp/

## Por que existe

Copiar o Design Context inteiro para o prompt de cada ferramenta é caro e desatualiza rápido. Um servidor [MCP](https://modelcontextprotocol.io/) deixa qualquer agente consultar só o que precisa (um componente, um token, um princípio) direto da fonte. O teste público da Atlassian mostrou que MCP e Skills gastam menos tokens que um DESIGN.md completo em uso de produção.

## O que vai entrar

Um servidor que lê os registros `current` e os tokens resolvidos deste repositório e expõe ferramentas como:

| Ferramenta (proposta) | Retorna |
| --- | --- |
| `list_components` | Índice compacto de componentes |
| `get_component` | Contrato de um componente |
| `get_tokens` | Tokens resolvidos para uma marca e um modo |
| `get_principles` | Princípios de `guidelines/` aplicáveis |
| `report_gap` | Abre um relatório de lacuna |

Referências: [shadcn MCP](https://ui.shadcn.com/docs/mcp), [WordPress design-system-mcp](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-design-system-mcp/).

> **v0:** só esta descrição. A implementação entra junto com a automação.

## Regras

- O servidor só serve `authority: current`.
- Registros de `concept/` só são servidos para trabalho no Design System, nunca para construir produto.
- Nunca é fonte de verdade: é uma saída gerada a partir dos registros.
