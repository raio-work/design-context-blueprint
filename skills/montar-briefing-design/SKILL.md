---
name: montar-briefing-design
description: Compila o que já se sabe sobre um desafio em um design brief com hipóteses agrupadas com as suas métricas. Use quando a pessoa já tiver insumos (análises, dados, PRD, pesquisa) e quiser formular hipóteses, definir métricas ou preparar o trabalho antes de gerar interface.
---

# Montar briefing de design

## Quando usar

- Há conhecimento acumulado e falta transformá-lo em hipóteses.
- A pessoa vai gerar interface e quer um insumo claro.

As skills `analisar-desafio` e `analisar-interface` ajudam a produzir insumos, mas não são pré-requisito.

## Contexto a carregar

- `_meta/templates/design-brief.md`
- `ops:discovery`, pelo formato de hipótese e de métrica
- `ops:framing`, pela classificação de evidências

## Passos

1. Reúna os insumos e liste as fontes usadas.
2. Preencha o desafio e o que já se sabe, preservando o tipo de cada afirmação.
3. Aponte contradições entre as fontes, sem escolher um lado em silêncio.
4. Formule de uma a três hipóteses que possam se provar erradas.
5. Associe a cada uma a métrica principal, o valor atual, o valor esperado e uma métrica de proteção.
6. Sugira o menor teste possível para cada hipótese.
7. Liste as lacunas e recomende o próximo passo.

## Limites

- MUST marcar cada afirmação como fato, inferência ou suposição, com a fonte dos fatos.
- MUST NOT inventar dado, métrica, citação ou usuário simulado como evidência.
- MUST escrever "a levantar" quando faltar o valor atual ou a meta. Nunca estimar.
- SHOULD dizer quando os insumos não bastam para uma hipótese e sugerir o que investigar.
- MUST NOT salvar o brief preenchido nesta base. Ele fica com o time de produto.

## Saída esperada

Um arquivo no formato de `_meta/templates/design-brief.md`, pronto para alimentar a exploração (`_meta/templates/exploration-brief.md`) ou a skill `gerar-tela`, quando existir.

## Exemplos

### Entrada

Análise da tela de envio, painel com 40% de abandono na etapa e registros de atendimento sobre documento recusado.

### Saída

**H1. Documentos aceitos visíveis antes do envio**

- **Hipótese:** acreditamos que mostrar os documentos aceitos antes do envio, para quem contrata pelo celular, vai reduzir o abandono, porque há atendimentos sobre documento recusado (fato: registros de atendimento). A relação entre recusa e abandono ainda é suposição.
- **Métrica principal:** abandono na etapa, de 40% para meta a levantar
- **Métrica de proteção:** contatos com o atendimento, valor atual a levantar
- **Menor teste possível:** incluir a lista na tela atual para parte das pessoas
