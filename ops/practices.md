---
kind: process
id: ops:practices
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: []
superseded_by: null
---

# Boas práticas por público

## Para quem cuida do Design Context

- Escrever registros que o agente consegue seguir: presente do indicativo, força declarada, exemplo e contraexemplo.
- Uma decisão por proposta, com racional e evidência.
- Revisar dentro de um prazo combinado.
- Triar lacunas com frequência: proposta, regra nova ou "não faremos".
- Manter o portão calibrado.
- Medir se o contexto funciona com testes de agente.
- Versionar e comunicar no CHANGELOG.

## Para quem consome o Design Context

- Começar pela pergunta e por duas ou três direções. Sem pergunta clara, ver [`discovery.md`](discovery.md).
- Escolher a fidelidade pela pergunta: direção pede rascunho, comportamento pede código.
- Compor antes de criar.
- Registrar a lacuna em vez de contornar.
- Nunca editar saídas geradas.
- Testar cedo com usuário.
- Arquivar a exploração depois do merge.

## Para o time de Design Ops

- Operar como orquestração do "design OS": contexto, ferramentas, pipeline, portão.
- Rituais mínimos (ver `rituals.md`).
