# guidelines/ · Camada 3. Guidelines

## Por que existe

São as regras que a experiência cumpre em qualquer marca e em qualquer produto. Orientam quem constrói o Design System e quem constrói produto, e dão ao agente critério para escolher entre duas composições válidas.

## O que entra

| Arquivo | Conteúdo |
| --- | --- |
| `principles.md` | Princípios com id (XP1, XP2...), enunciado testável em MUST ou SHOULD, exemplo e contraexemplo |
| `accessibility.md` | Nível de conformidade e o que precisa ser percebido em cada estado, incluindo movimento reduzido |
| `usability.md` | Orientação, controle, prevenção de erro, interrupção |
| `content.md` | Regras universais de escrita de interface |
| `states/` | Estados do usuário, do sistema e do agente |

## Como decidir se algo entra aqui

**Se troco a marca ou o produto, a regra muda?** Se não muda, é guideline. Se muda:

| O que muda | Onde vai |
| --- | --- |
| Tom de voz, vocabulário de marca | `brands/<marca>/voice.md` |
| Navegação, full page ou drawer, tipos de jornada, feedbacks | `system/mural/` |
| Duração, curva e uso de motion | `system/foundations/motion.md` |
| Regra de negócio, vocabulário de produto | `product/`, `_meta/glossary.md` |

## O que não entra

- Valores exatos (cores, espaços, durações): são tokens em `brands/` ou `system/tokens/`.
- Especificação de componente: vai em `system/components/`.
- Expressão visual: vai em `concept/look-and-feel.md`.

## Regras

- Pode referenciar `brands/` e `concept/`. Não referencia `system/` nem `product/`.
- Dono: design owners de guidelines (placeholder em `_meta/governance/owners.yaml`).
