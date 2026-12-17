---
kind: process
id: ops:tracks/context
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: [ops:principles, ops:gate]
superseded_by: null
---

# Trilha 1. Estudo e evolução do Design Context

Qualquer mudança de Marca, Concept, Guidelines ou Design System vira uma proposta de mudança escrita (PR/MR, conforme a plataforma), revisada pelo dono do assunto.

## Gatilhos

- Uma exploração da trilha 2 bateu no portão "Para e propõe".
- Um relatório de lacuna mostra que o contexto não cobre um caso.
- Pesquisa, dado de uso ou auditoria (acessibilidade, marca) aponta um problema.
- Nova marca, rebrand ou novo produto no ecossistema.

## Fluxo

1. **Estudar.** Explorar com o meio que fizer sentido. Gerar duas ou três direções. Nada aqui governa.
2. **Escrever a proposta.** Proposta (template `_meta/templates/change-proposal.md`) com o registro em `draft`, os tokens afetados e, se atravessa camadas, um `DEC-NNN` em `decisions/`.
3. **Revisar.** O dono aprova, pede mudanças ou deixa considerações para a próxima rodada.
4. **Promover.** O registro vira `current`; o anterior vira `archived` com `superseded_by`.
5. **Distribuir.** Saídas regeneradas (DESIGN.md, llms.txt, AGENTS.md, MCP) e entrada no CHANGELOG.

## Quem revisa o quê

| Camada | Exemplos | Revisor obrigatório |
| --- | --- | --- |
| Marca | Paleta, voz, logo, primitivos | Dono da marca |
| Concept | Visão, look & feel, fluxos-chave | Dono do concept |
| Guidelines | Princípios, acessibilidade, usabilidade, UX writing, estados | Dono de guidelines |
| Design System | Token semântico, componente, padrão, template, mural | Dono do DS + engenharia quando há código |
| Entre camadas | Afeta duas camadas ou mais | Donos de todas as camadas afetadas |

> v0: sem donos definidos e sem CI, as etapas 3 a 5 são feitas manualmente.
