# AGENTS.md

Instrução canônica para qualquer agente (Claude Code, Cursor, Copilot, Stitch, servidores MCP) que leia ou altere este repositório, ou que construa produto a partir dele. Outros arquivos de instrução (como `CLAUDE.md`) apenas apontam para cá.

> **v0.3.0 · estrutura.** A base ainda não tem registros `current`. Enquanto isso for verdade, não há decisão de design vigente: não invente valores, componentes ou regras de marca a partir deste repositório.

## O que é este repositório

Um **Design Context**: decisões de design de uma ou mais marcas, escritas como registros Markdown com front matter e tokens DTCG. Cinco camadas, com dependência numa direção só:

1. `brands/` Marca
2. `concept/` Concept (visão, look & feel, referências, fluxos-chave, passagem para o DS)
3. `guidelines/` Guidelines (princípios, acessibilidade, usabilidade, conteúdo, estados)
4. `system/` Design System (tokens, fundamentos, componentes, padrões, templates, mural)
5. `product/` Produto e jornadas

Transversais: `docs/` (orientação, não governa), `decisions/` (decisões entre camadas), `ops/` (processo), `skills/`, `mcp/`, `_meta/` (templates, schemas, donos, glossário, adaptadores de plataforma).

## Como ler

- MUST usar apenas registros com `authority: current`. Ignore `draft` e `archived`.
- MUST tratar tokens (`*.tokens.json`) como normativos e a prosa como racional. Em conflito, o token vence e o conflito é reportado.
- MUST respeitar a força declarada nas regras: MUST, MUST NOT, SHOULD, SHOULD NOT.
- MUST NOT tratar `docs/` como regra. São documentos de orientação; em conflito com um registro `current`, o registro vence.
- MUST NOT usar `concept/` como fonte para construir tela de produto, mesmo quando `current`. O concept orienta a construção do Design System. Para compor produto, use `system/`, começando por `system/mural/`.
- MUST, no mural, usar o registro da pasta do tema quando existir; o que o tema não define vem de `system/mural/_shared/`.
- MUST NOT inferir aprovação de merge, silêncio ou uso. Aprovação está em `approved_by` e `approved_at`.
- SHOULD resolver referências (`references:`) antes de agir sobre um registro.
- Um registro `archived` aponta para o substituto em `superseded_by`. Siga para o substituto.

## Portão: o que pode seguir e o que precisa parar

<!-- Trecho que será GERADO a partir de ops/gate.md. Na v0 é mantido à mão. -->

| Nível | Quando | O que fazer |
| --- | --- | --- |
| **Segue** | Compor telas com componentes, variantes e tokens semânticos existentes; texto dentro das regras de voz; padrão existente aplicado a uma jornada nova | Construa sem pedir revisão de contexto |
| **Segue e registra** | Variante permitida mas incomum; ajuste local de layout dentro do grid; caso não coberto que não contraria nenhuma regra | Construa e abra um relatório de lacuna (template em `_meta/templates/gap-report.md`) |
| **Para e propõe** | Componente ou padrão novo; token novo ou valor cru (cor, espaço, raio fora dos tokens); mudança de comportamento ou acessibilidade de componente; contrariar regra MUST/MUST NOT; mudança de marca ou voz | Interrompa e avise a pessoa. Ela abre uma proposta (trilha 1 em `ops/tracks/context.md`) ou volta a usar o que existe |

## Antes de gerar interface

- SHOULD, quando faltar clareza sobre o problema, sugerir as skills `analisar-desafio`, `analisar-interface` ou `montar-briefing-design` e seguir com o pedido, declarando as suposições. Discovery é orientação (`ops/framing.md` e `ops/discovery.md`), nunca bloqueio. Por não serem decisão de design, as duas podem ser consultadas mesmo em `draft`.
- MUST NOT apresentar suposição como fato nem inventar evidência sobre pessoas, dados ou métricas.

## Como escrever ou alterar registros

- MUST partir do template do tipo em `_meta/templates/` e preencher o front matter definido em `_meta/schemas/record.schema.json`.
- MUST criar registros novos como `authority: draft`. Só uma pessoa dona da camada promove para `current`.
- MUST escrever no presente do indicativo, descrevendo o sistema, não o projeto. Sem histórico, pesquisa ou status no corpo.
- MUST NOT referenciar uma camada de baixo a partir de uma de cima (ex.: `brands/` não referencia `system/`). Única exceção: `concept/handoff.md`, que aponta o destino de cada decisão do concept.
- MUST NOT editar saídas geradas: `llms.txt`, `brands/*/DESIGN.md`, trechos marcados como gerados neste arquivo.
- SHOULD incluir exemplo e contraexemplo em cada regra.
- Mudança que atravessa camadas MUST vir com um registro de decisão em `decisions/`.

## Convenções

- Ids: `<camada>:<caminho>` (ex.: `guidelines:XP3`, `system:components/Button`, `brand:<marca>/voice`). Decisões: `DEC-NNN`. Decisões de Ops: `OPS-NNN`.
- Arquivos e pastas em inglês, kebab-case; componentes em PascalCase. Exceção: nomes de skills em português, verbo + objeto (ex.: `analisar-desafio`). Conteúdo em pt-BR.
- Tokens: DTCG 2025.10, extensão `.tokens.json`.
- Branches (a partir da v1): `<usuario>/<assunto>-<descricao-curta>`.

## Na v0

- Mudanças direto na branch principal são permitidas.
- Donos não definidos (`_meta/governance/owners.yaml` com placeholders).
- Sem CI: ninguém valida schema, links ou DTCG automaticamente. Valide manualmente contra `_meta/schemas/`.
