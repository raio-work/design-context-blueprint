# concept/ · Camada 2. Concept

## Por que existe

O concept é a visão de como a experiência dos produtos pode vir a ser. Ele transforma os aprendizados sobre os desafios da empresa em uma direção visual e de interação que orienta a evolução dos canais digitais ao longo do tempo. É um pré-trabalho: existe **antes** do Design System e orienta a construção dele.

## O que é

- Uma proposta visual que se comunica com os conceitos trabalhados no Discovery.
- Um estudo com foco na amplitude de composições, para dar suporte à construção do Design System.

## O que não é

- Não contempla regras de negócio nem decisões de produto.
- Não contempla o fluxo completo do caso de uso.
- Não representa a tela final que estará disponível para as pessoas.

## O que entra

| Arquivo | Conteúdo |
| --- | --- |
| `vision.md` | Desafios, aprendizados do Discovery e a visão que orienta os canais digitais |
| `look-and-feel.md` | Expressão visual: densidade, hierarquia, contraste, forma, elevação, personalidade de motion, variações por marca e tema |
| `references/` | Referências visuais, sempre com descrição em texto |
| `flows/` | De 5 a 10 fluxos-chave que exploram navegação, hierarquia, tipos de jornada e padrões de interação |
| `handoff.md` | Passagem para o Design System: o que foi adotado, adaptado ou descartado |

## O que não entra

- Componentes, tokens e temas oficiais: vão em `system/`.
- Regras que valem para qualquer marca e produto: vão em `guidelines/`.
- Composições oficiais feitas com o Design System: vão em `system/mural/`.
- Regras de negócio e fluxos completos: vão em `product/`.

## Regras

- O concept orienta quem constrói o Design System. MUST NOT ser usado como fonte para construir tela de produto, mesmo quando `current`.
- Pode referenciar `brands/`. Não referencia `guidelines/`, `system/` nem `product/`. Única exceção: `handoff.md`, que aponta o destino de cada decisão.
- Há um concept vigente por vez. Um novo concept substitui o anterior, que continua disponível no histórico do Git.
- Quando a regra é por marca, use `applies_to: [brand:<marca>]`.
- Dono: time de concept ou laboratório (placeholder em `_meta/governance/owners.yaml`).
