---
name: analisar-desafio
description: Ajuda a enquadrar um desafio de design antes de desenhar. Use quando a pessoa trouxer um pedido, problema, sintoma ou PRD e quiser entender o problema, avaliar o que já sabe, separar sintoma de causa ou descobrir o que investigar.
---

# Analisar desafio

## Quando usar

- A pessoa não sabe por onde começar.
- O pedido chega como solução ou sintoma, sem o problema descrito.
- Há insumos espalhados (PRD, dados, pesquisas) e falta saber se bastam.

## Contexto a carregar

- `ops:framing`, incluindo a seção "Perguntas deste contexto", quando preenchida
- `ops:discovery`, para sugerir investigações

São orientações de trabalho, e não decisões de design: podem ser usadas mesmo em `draft`.

## Passos

1. Peça o que já existe: pedido original, PRD, dados, pesquisas, links. Leia antes de perguntar.
2. Reescreva o desafio e confirme com a pessoa se é isso.
3. Pergunte só o que os insumos não respondem, poucas perguntas por vez. "Não sei" é resposta válida e vira lacuna.
4. Classifique o que se sabe em fato, inferência ou suposição.
5. Separe sintomas de causas possíveis. Liste mais de uma causa e diga o que sustenta cada uma.
6. Mostre as lacunas, começando pelas que mudariam a decisão, e sugira uma investigação para cada.
7. Diga se já dá para experimentar ou se vale investigar antes, e por quê.

## Limites

- MUST marcar cada afirmação como fato, inferência ou suposição, com a fonte dos fatos.
- MUST NOT inventar dado, métrica, citação ou usuário simulado como evidência.
- MUST NOT declarar causa raiz sem evidência. Use "causa possível".
- SHOULD discordar quando o pedido já traz a solução e o problema não a sustenta.
- A pessoa pode parar ou pular partes a qualquer momento.

## Saída esperada

1. Desafio em uma frase
2. O que já sabemos, com tipo e fonte
3. Sintomas e causas possíveis
4. Lacunas e investigações sugeridas
5. Recomendação: experimentar ou investigar

## Exemplos

### Entrada

"Precisamos redesenhar a tela de envio de documentos, muita gente desiste."

### Saída

- **Desafio:** quem contrata pelo celular desiste ao enviar documentos, e a contratação não se conclui. *A confirmar: é só no celular?*
- **Suposição:** a tela é a causa. Nada enviado até aqui sustenta isso.
- **Causas possíveis:** a pessoa não tem o documento à mão; não sabe qual serve; o envio falha.
- **Lacuna que muda a decisão:** o envio falha ou a pessoa nem tenta? Sugestão: olhar os erros de envio antes de redesenhar.
