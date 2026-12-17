---
kind: decision
id: DEC-001
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: [concept:vision, concept:handoff, guidelines:principles, guidelines:usability, system:mural/_shared/navigation]
superseded_by: null
---

# DEC-001. Separar Experiência em Concept e Guidelines, e criar o Mural

- **Data:** 2026-12-17
- **Camadas afetadas:** concept, guidelines, ds

## Contexto

A pasta `experience/` reunia duas coisas de natureza diferente: a visão da experiência (look & feel, referências visuais), que orienta, e os padrões (acessibilidade, conteúdo, estados), que obrigam. No trabalho real elas têm times, momentos e usos distintos.

O concept vem antes do Design System e não contém nenhum artefato dele. Depois do Design System, os mesmos fluxos-chave são refeitos com artefatos oficiais no mural, que passa a ser a referência para projetar produto. A estrutura anterior não tinha lugar para o mural nem para a passagem entre os dois.

## Decisão

- A base tem cinco camadas: Marca → Concept → Guidelines → Design System → Produto.
- `concept/` guarda a visão e orienta a construção do Design System. Nunca é fonte para tela de produto, mesmo quando `current`.
- `guidelines/` guarda só o que não muda quando mudam a marca ou o produto.
- `system/mural/` guarda a composição oficial, com base comum em `_shared/` e pasta de tema só para o que muda na composição.
- `concept/handoff.md` registra o que foi adotado, adaptado ou descartado. É a única exceção à regra de dependência em uma direção.
- Motion não tem arquivo em guidelines: a personalidade fica no look & feel, o uso em `system/foundations/motion.md` e o movimento reduzido em `guidelines/accessibility.md`.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Manter `experience/` com donos por arquivo | Resolve a propriedade, mas não deixa claro que o concept orienta e as guidelines obrigam |
| Colocar o mural dentro de guidelines | Cria ciclo: o DS depende das guidelines e o mural depende do DS |
| Navegação em guidelines | Muda conforme o produto e o tema |
| Mural completo por tema | Multiplica composições quase iguais, que divergem com o tempo |
| Uma pasta por concept | Estrutura a mais para o uso atual; o histórico do Git guarda os concepts anteriores |

## Consequências

- Ids `experience:*` deixam de existir e passam a `concept:*` ou `guidelines:*`.
- Um novo concept substitui o anterior na pasta. SHOULD marcar uma versão no Git antes da substituição.
- A fronteira entre `system/mural/`, `system/patterns/` e `system/templates/` ainda precisa ser definida.

## Evidência

Prática de trabalho do time de design descrita na revisão de 17/12/2026.
