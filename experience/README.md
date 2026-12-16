# experience/ · Camada 2. Experiência (o Conceito)

## Por que existe

É a ponte entre a marca e a interface. A marca diz quem somos; esta camada diz **como isso se comporta numa experiência digital**: quais princípios guiam escolhas, como a personalidade vira densidade, contraste, forma e movimento, como falamos em cada estado e o que precisa ser percebido por qualquer pessoa.

Sem esta camada, o Design System vira só uma biblioteca de peças, e o agente não tem critério para escolher entre duas composições válidas.

## O que entra

| Arquivo | Conteúdo |
| --- | --- |
| `principles.md` | Princípios com id (XP1, XP2...), enunciado testável em MUST ou SHOULD, exemplo e contraexemplo |
| `look-and-feel.md` | Densidade, hierarquia, contraste, forma, elevação, personalidade de motion |
| `content.md` | Conteúdo e UX writing: mensagens, erros, estados vazios, confirmações |
| `accessibility.md` | Acessibilidade como intenção: o que precisa ser percebido em cada estado, além do mínimo técnico |
| `states/` | Estados do usuário, do sistema e do agente |

## O que não entra

- Valores exatos (cores, espaços, durações): são tokens em `brands/` ou `system/tokens/`.
- Especificação de componente: vai em `system/components/`.

## Regras

- Pode referenciar `brands/`. Não referencia `system/` nem `product/`.
- Quando a regra é por marca, use `applies_to: [brand:<marca>]`.
- Dono: design owners de experiência (placeholder em `_meta/governance/owners.yaml`).
