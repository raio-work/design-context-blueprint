# system/ · Camada 4. Design System

## Por que existe

É onde a marca, o concept e as guidelines viram peças concretas e reutilizáveis: tokens, fundamentos, componentes, padrões e templates. É a camada que a construção de produto mais consome, e por isso precisa ser a mais precisa: cada valor existe como token, cada componente tem um contrato que diz o que é permitido e o que é proibido.

O Design System é **neutro de marca**: ele controla comportamento, acessibilidade e qualidade. Cada marca entra como tema via tokens, resolvidos pelo arquivo `tokens/design-context.resolver.json`.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `tokens/` | Tokens semânticos e de componente (DTCG 2025.10) e o resolver marca × modo |
| `foundations/` | Fundamentos em prosa que referenciam tokens: cor, tipografia, espaço, forma, elevação, motion, grid |
| `components/` | Um contrato (`<Componente>.spec.md`) por componente |
| `patterns/` | Famílias (contratos entre componentes irmãos) e fluxos recorrentes |
| `templates/` | Composição de página e de bloco |
| `mural/` | Referência oficial de composição: navegação, intervenção, tipos de jornada, feedbacks e fluxos-chave |

> Atenção: `system/templates/` são **templates de interface** (layouts de página). Templates de **registro** (arquivos para copiar) ficam em `_meta/templates/`.

## O que não entra

- Valores crus de marca: ficam em `brands/<marca>/tokens/primitives.tokens.json`.
- Código dos componentes: na v0 ainda não há pacote de código. Quando houver, pode viver em `packages/` neste repo ou num repo próprio que depende deste.

## Regras

- Pode referenciar `brands/`, `concept/` e `guidelines/`. Não referencia `product/`.
- MUST NOT usar valor cru em fundamentos ou componentes; sempre um token.
- Dono: design owners do DS, com engenharia em tokens de componente e código (placeholder em `_meta/governance/owners.yaml`).
