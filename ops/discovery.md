---
kind: process
id: ops:discovery
authority: draft
owners: []
approved_by: null
approved_at: null
applies_to: [all]
references: [ops:principles, ops:framing]
superseded_by: null
---


# Discovery

Orientação para investigar um desafio de design antes de gerar interface. Não é uma sequência de etapas: cada parte pode ser usada sozinha, em qualquer ordem, na profundidade que o problema pede.

Aqui mora só o método. Pesquisa, dados e conhecimento de produto ficam com o time de produto.

## Por onde começar

| Se a situação é... | Comece por |
| --- | --- |
| Recebi um pedido e não sei qual é o problema | [`framing.md`](framing.md) ou a skill [`analisar-desafio`](../skills/analisar-desafio/SKILL.md) |
| Já existe uma interface e quero entender o que não funciona | A skill [`analisar-interface`](../skills/analisar-interface/SKILL.md) |
| Sei o problema, mas não o motivo | "Qual investigação ajuda", abaixo |
| Tenho muito material e preciso organizar | A skill [`montar-briefing-design`](../skills/montar-briefing-design/SKILL.md) |
| Já tenho hipótese e métrica | Direto para a [trilha de produto](tracks/product.md) |

## Qual investigação ajuda

Comece pela pergunta, não pelo método.

| O que falta saber | Investigação sugerida |
| --- | --- |
| Onde e quanto o problema acontece | Dados de uso, funil, gravações de sessão |
| Por que acontece | Entrevista, observação de uso, leitura de atendimentos |
| Se as pessoas conseguem usar a interface | Teste de usabilidade, avaliação heurística |
| Se alguém fica de fora | Revisão de acessibilidade, uso com tecnologia assistiva |
| Como a jornada funciona de ponta a ponta | Mapa de jornada, service blueprint |
| O que a pessoa tenta resolver | Entrevista sobre a última vez que a situação aconteceu |
| Se a estrutura faz sentido para quem usa | Card sorting, teste de árvore |
| Como a interface é feita hoje | Inventário de telas, componentes, estados e textos |
| Se o problema é da interface ou da regra | Mapa de regras com produto, operação e tecnologia |
| Como outros resolvem | Benchmark, que inspira direção mas não prova que funciona aqui |

- SHOULD combinar uma fonte que mostra **quanto** com uma que mostra **por quê**.
- SHOULD parar quando a próxima investigação não mudaria a decisão.

## Tipos de atrito

Vocabulário comum para descrever o que se observa em uma interface:

| Atrito | Como aparece |
| --- | --- |
| Compreensão | A pessoa não entende o termo, a opção ou o que vai acontecer |
| Orientação | Não sabe onde está, o que falta ou como voltar |
| Esforço | Passos, campos ou decisões demais para o objetivo |
| Confiança | Hesita por falta de informação, segurança ou transparência |
| Erro e recuperação | Erra com facilidade ou não consegue corrigir |
| Acesso | Não percebe ou não opera a interface |
| Desempenho | Espera, instabilidade, perda do que já foi feito |
| Regra | A interface funciona, mas a regra impede o objetivo |

Nem todo atrito é defeito: uma confirmação antes de uma ação irreversível protege a pessoa.

## Da suposição à hipótese

Uma hipótese é uma suposição escrita de um jeito que pode se provar errada:

> Acreditamos que **<mudança>** para **<quem>** vai gerar **<resultado>**, porque **<evidência ou suposição>**. Saberemos que sim quando **<métrica>** chegar a **<valor>** em **<prazo>**.

**Exemplo:** acreditamos que mostrar quais documentos são aceitos antes do envio vai reduzir o abandono de quem contrata pelo celular, porque parte dos atendimentos é sobre documento recusado. Saberemos que sim quando o abandono na etapa cair de 40% para 30% em quatro semanas.

**Contraexemplo:** "acreditamos que uma tela mais moderna vai melhorar a experiência". Não diz para quem, por quê nem como saber.

## Da hipótese à métrica

| Papel | Pergunta | Exemplo |
| --- | --- | --- |
| Principal | O que muda se a hipótese for verdadeira? | Abandono na etapa |
| De apoio | Que sinal aparece antes? | Documentos aceitos na primeira tentativa |
| De proteção | O que não pode piorar? | Contatos com o atendimento |

- SHOULD registrar o valor atual antes de mudar. Sem ele, não há como saber se melhorou.
- SHOULD definir o valor que confirma ou derruba a hipótese antes do teste.
- SHOULD preferir comportamento a opinião, e resultado a volume de uso.

Estas são métricas do produto. Os indicadores do próprio Design Ops ficam em [`metrics.md`](metrics.md).

## O que sai daqui

Quando ajudar, o resultado vira um design brief ([template](../_meta/templates/design-brief.md)), guardado no repositório ou na ferramenta do time de produto. Ele alimenta:

- a visão em [`concept/`](../concept/), quando o desafio pede uma nova direção;
- a [trilha 1](tracks/context.md), quando o Design Context precisa evoluir;
- a [trilha 2](tracks/product.md), como insumo para explorar e gerar interface.
