---
kind: process
id: ops:principles
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: []
superseded_by: null
---

# Princípios de operação

Valem para as duas trilhas.

1. **Decisão é contexto aprovado no repositório, não artefato visual.** Rascunho, protótipo ou tela gerada ilustram e testam. Só um registro `current`, aprovado por proposta de mudança, governa.
2. **O dono do assunto decide.** Cada camada tem donos declarados em `_meta/governance/owners.yaml`. Aprovação nunca é inferida de merge, silêncio ou uso.
3. **Testar com o que existe antes de criar.** Toda exploração usa componentes e tokens reais. Padrão novo só nasce depois de provado que os existentes não resolvem.
4. **Todo ambiente está conectado ao Design Context.** Canvas, gerador ou IDE recebem o mesmo contexto (MCP, AGENTS.md, Skills ou DESIGN.md gerado).
5. **O agente sabe onde parar.** O AGENTS.md diz o que segue sem revisão e o que exige proposta (ver `gate.md`).
6. **Tudo é rastreável.** Mudança entra por branch e proposta de mudança, com link para a exploração e a evidência. Exploração é arquivada, nunca apagada.
7. **Processo na medida.** Cada ritual existe para destravar uma decisão. Se não destrava, sai.
