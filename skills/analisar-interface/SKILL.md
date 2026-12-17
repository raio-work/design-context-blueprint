---
name: analisar-interface
description: Examina uma interface que já existe e lista atritos com a evidência de cada um. Use quando a pessoa enviar tela, fluxo, link ou código de um produto atual e quiser um diagnóstico, uma análise de UX ou entender o que pode não estar funcionando.
---

# Analisar interface

## Quando usar

- Existe uma interface em uso e a pessoa quer entender os atritos.
- É preciso um retrato da situação atual antes de propor mudança.

Não substitui teste com usuários: mostra onde olhar, não o que as pessoas sentem.

## Contexto a carregar

- `ops:discovery`, pelos tipos de atrito
- `guidelines:usability`, `guidelines:accessibility`, `guidelines:content` e `guidelines:states/*`, quando `current`
- `system/mural/` e contratos de componente, quando `current` e a interface usar o Design System

Sem registros `current`, use heurísticas conhecidas (Nielsen, WCAG) e diga qual usou.

## Passos

1. Confirme o objetivo da tela, para quem é e o que a pessoa tenta fazer. Se não souber, declare a suposição.
2. Diga o que foi examinado e o que não foi: estados, erros, tamanhos de tela, conteúdo real, uso com leitor de tela.
3. Descreva o que a interface faz hoje, sem julgar.
4. Percorra a tarefa principal e registre cada atrito com local, evidência, tipo e efeito provável.
5. Ordene pelo efeito na tarefa, não pela facilidade de corrigir.
6. Registre o que funciona e deve ser preservado.
7. Liste o que só dados ou pessoas podem responder.

## Limites

- MUST marcar cada afirmação como fato, inferência ou suposição, com a fonte dos fatos.
- MUST NOT inventar dado, métrica, citação ou usuário simulado como evidência.
- MUST NOT afirmar o motivo de um comportamento só pela tela. A tela mostra o atrito, não a causa.
- MUST NOT afirmar conformidade de acessibilidade a partir de imagem. Contraste e estrutura podem ser apontados como risco a verificar.
- MUST NOT propor redesenho, a menos que a pessoa peça.

## Saída esperada

| # | Onde | O que se observa | Tipo de atrito | Efeito provável | Severidade | Como confirmar |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | alta, média ou baixa | |

Mais: o que foi examinado e o que ficou de fora, o que preservar e as perguntas em aberto.

## Exemplos

### Entrada

Imagem da tela de envio de documentos no celular.

### Saída

| # | Onde | O que se observa | Tipo de atrito | Efeito provável | Severidade | Como confirmar |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Abaixo do título | Não há lista de documentos aceitos (fato: imagem) | Compreensão | Envio do documento errado (inferência) | Alta | Motivos de recusa |

**Fora da análise:** mensagem de erro e tela de sucesso, que não foram enviadas.
