---
kind: process
id: ops:tracks/product
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: [ops:principles, ops:gate, ops:discovery]
superseded_by: null
---

# Trilha 2. Estudo e evolução de jornadas de produto

Toda exploração de jornada usa componentes e tokens reais, conectada ao Design Context, qualquer que seja a ferramenta.

## Modos de trabalho

|  | Design to code | Design in code |
| --- | --- | --- |
| O que é | Artefato visual transformado em código por processo agêntico | Criar e iterar direto no código |
| Ferramentas | Figma (biblioteca + MCP + Code Connect), Stitch, Lovable | IDE + LLM (Claude Code, Cursor), canvas que escreve no repo |
| Conexão | Biblioteca sincronizada, DESIGN.md gerado, MCP | MCP, AGENTS.md do produto, Skills |
| Saída | Artefato + proposta de código gerada | Branch e proposta de mudança no repo do produto |
| Conta na plataforma Git | Não precisa | Precisa |

## Fluxo

1. **Começar pela pergunta** (template `_meta/templates/exploration-brief.md`). Duas ou três direções. Se a pergunta ainda não está clara, [`../discovery.md`](../discovery.md) ajuda a chegar nela.
2. **Explorar com o que existe.**
3. **Passar pelo portão** (`gate.md`).
4. **Testar cedo** com usuário.
5. **Entregar por proposta de mudança** (PR/MR) ao responsável pelo código do produto, com link para a pergunta e a evidência.
6. **Arquivar a exploração** depois do merge. A referência passa a ser o produto e o Design Context.

Se a exploração revela que o contexto precisa mudar, ela vira gatilho da trilha 1.
