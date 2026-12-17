---
kind: process
id: ops:framing
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: [ops:principles, ops:discovery]
superseded_by: null
---


# Como trazer o desafio

Orientação para transformar um pedido em um problema de design bem descrito e para avaliar o que já se sabe sobre ele. Não é etapa obrigatória: use o que ajudar.

Skill de apoio: [`analisar-desafio`](../skills/analisar-desafio/SKILL.md).

## Do pedido ao desafio

Um pedido costuma chegar como solução ("precisamos de um dashboard") ou como sintoma ("a conversão caiu"). O desafio descreve quem tem a dificuldade, em que situação e com que efeito.

| O que chega | O que é | Pergunta que ajuda |
| --- | --- | --- |
| "Precisamos de um dashboard" | Solução | O que a pessoa não consegue fazer hoje sem ele? |
| "A conversão caiu" | Sintoma | Em que ponto, para quem e desde quando? |
| "As pessoas não entendem a tela" | Interpretação | O que foi observado que leva a essa leitura? |
| "Quem contrata pelo celular desiste ao enviar documentos" | Desafio | O que já sabemos sobre o motivo? |

Formato sugerido: **<quem>** tem dificuldade em **<o quê>** quando **<situação>**, e isso causa **<efeito para a pessoa e para o negócio>**.

## Sintoma e causa raiz

- O sintoma é o que se observa. A causa é o que, se mudar, faz o sintoma sumir.
- SHOULD listar mais de uma causa possível antes de escolher uma para investigar.
- SHOULD considerar causas fora da interface: regra de negócio, operação, tecnologia, comunicação, expectativa criada em outro canal.
- Teste rápido: se esta causa for corrigida, o sintoma ainda pode acontecer? Se sim, há outra causa.

**Exemplo:** o abandono no envio de documentos pode vir do tamanho do arquivo, da falta de clareza sobre qual documento serve ou de a pessoa não ter o documento à mão. Só uma delas se resolve mudando o texto da tela.

**Contraexemplo:** "o abandono acontece porque o botão não tem destaque", sem nada observado que sustente a relação.

## O que já se tem

Antes de investigar, vale reunir o que existe:

| Insumo | O que costuma responder |
| --- | --- |
| PRD ou documento de produto | Objetivo, público, regras, o que está fora do escopo |
| Dados de uso | Onde, quanto e para quem acontece |
| Pesquisas anteriores | Por que acontece, com que palavras as pessoas descrevem |
| Atendimento, reclamações, avaliações | O que incomoda a ponto de gerar contato |
| Interface atual | Como a jornada funciona hoje |
| Pessoas de produto, tecnologia, operação e negócio | Restrições e histórico |

Quando há um PRD, SHOULD verificar se ele diz qual é o problema, para quem, como medir e o que fica de fora. O que faltar vira lacuna.

## Fato, inferência ou suposição

| Tipo | O que é | Exemplo |
| --- | --- | --- |
| Fato | Tem fonte que pode ser consultada | "40% abandonam nesta etapa (painel de uso, novembro)" |
| Inferência | Leitura feita a partir de um fato | "A etapa parece mais longa do que o esperado" |
| Suposição | Ainda sem evidência | "As pessoas não confiam em enviar o documento" |

- MUST NOT apresentar suposição ou inferência como fato.
- SHOULD indicar a fonte e a data de cada fato.

## Já dá para experimentar?

A confiança vem da evidência, não da familiaridade com o produto. Três perguntas ajudam:

1. O que sabemos sobre o problema vem de fonte ou de impressão?
2. O que acontece se estivermos errados? É fácil voltar atrás?
3. Uma versão experimental responderia à dúvida mais rápido que uma investigação?

| Situação | Sugestão |
| --- | --- |
| Evidência razoável, erro barato | Experimentar já |
| Pouca evidência, erro barato | Experimentar para aprender, com a suposição declarada |
| Evidência razoável, erro caro | Experimentar em escala pequena |
| Pouca evidência, erro caro | Investigar antes (ver [`discovery.md`](discovery.md)) |

## Perguntas deste contexto

<!--
Vazio na base. Ao levar a base para um cliente, preencha com ele as perguntas
que abrem um diagnóstico naquele contexto. Adapte aqui e deixe o resto do arquivo
como está, para que melhorias da base possam ser trazidas depois.
-->
