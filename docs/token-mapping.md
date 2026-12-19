# Token mapping: do design multimarcas ao shadcn

Dec 19, 2026 · @Alexander Arrebola

> **Documento de orientação, não registro.** Este doc explica como as decisões de design chegam a uma biblioteca de código, mas não governa: só registros com `authority: current` governam. Ver [docs/README.md](README.md).

## Versão e escopo

**v0.1.0 · rascunho inicial.** Par prático do [Agent-Ready Design Context](design-context.md) e do [Design Ops para Design Agêntico](design-ops.md): mostra o caminho de uma decisão de marca, tema, modo e componente desde o Design até a lib de código, com o shadcn/ui como exemplo. Validado num estudo com o arquivo de tokens e os componentes do Core Web (Figma) e o Button e o Alert do shadcn new-york-v4.

## Resumo

O Design decide pouco e com nomes de papel; o código traduz esses papéis para o vocabulário de cada biblioteca, sem editar a biblioteca. A tradução se chama token mapping e é feita por um agente que lê o Design Context, gera o tema e audita o resultado.

1. **No Design, cada camada responde a uma pergunta só.** A marca dá os valores crus (primitivos), o sistema dá os papéis (semânticos), o modo e o tema trocam o valor por trás do papel, e o componente registra as próprias medidas (contrato).
2. **O Design Context guarda essas decisões como dados e regras.** São tokens DTCG, um resolver que combina marca, tema e modo, e um contrato por componente, com tokens e spec. Ferramenta de protótipo nenhuma é a fonte.
3. **A biblioteca de código não muda.** No shadcn, o agente liga os nomes que a biblioteca já usa (`--primary`, `rounded-md`, `text-sm`) aos papéis. Liga também os atributos que ela já renderiza (`data-variant`, `data-size`) às decisões do componente.
4. **O mapeamento é verificável.** Cada classe do componente original é classificada: decisão do contrato, token, estado calculado, sem decisão no Design ou sem token. Se for preciso editar o componente, o mapeamento falhou.
5. **Validado num estudo real:** tokens do arquivo Design Tokens, componentes do Core Web e Button e Alert do shadcn new-york-v4. No navegador, o Button mede 56px, padding 24 e raio 16, e o Alert mede 96px com padding 12/12/12/24, como no Figma. Os arquivos do shadcn continuam idênticos ao original.

## Princípios e decisões

Sete decisões sustentam o modelo. Cada uma veio de um erro ou de uma lacuna encontrada no estudo.

| Decisão | Por quê | O que muda na prática |
| --- | --- | --- |
| O Design Context é a norma; Figma e código são consumidores | A decisão precisa ser legível por pessoas e por agentes, fora de qualquer ferramenta | O Figma espelha o Design Context; o código é gerado a partir dele |
| Design nomeia por papel, não por aparência | `action.primary.bg` sobrevive a troca de marca, tema e modo; `grey-900` não | Componentes e telas nunca apontam para primitivos de cor |
| Marca, tema e modo são eixos independentes | Multimarca vira combinação, não cópia do sistema | Uma marca nova = um arquivo de primitivos (e, se preciso, sobrescritas) |
| Token não basta: componente tem contrato | Altura, padding e tipografia de um botão são decisões do componente, não da escala | Cada componente do Design System tem `*.tokens.json` + `*.spec.md` |
| A biblioteca de código não é editada | Atualizar o shadcn precisa continuar trivial, e editar o componente esconde a decisão | O ajuste fica só em valores: tema (nomes) e camada de contratos (atributos) |
| O de-para é explícito e versionado | O papel de um nome do shadcn é definido pelo uso dele, e isso é julgamento, não regra fixa | Um arquivo `design-context.adapter.json` por produto, com o porquê de cada escolha |
| Onde falta decisão, o agente para | Inventar medida no código cria um Design System paralelo | Variante sem decisão fica como a biblioteca desenhou e vira pendência de Design |

O teste de tudo isso é simples: **se foi preciso mudar a estrutura ou o nome de algo no shadcn, o mapeamento falhou.**

## Modelo de camadas

Quatro camadas de decisão atravessam três lugares: nascem no Figma, viram norma no Design Context e chegam ao shadcn pelo agente. Cada camada só aponta para a de cima; nenhuma tela ou componente aponta direto para um primitivo.

```text
                         publica                          agente
                Design (Figma)          Design Context (norma)          Código (shadcn)
Primitivos      Coleção por marca   ──▶ brands/<marca>/             ──▶ --colors-grey-900
da marca        grey/900, size/7x       primitives.tokens.json          sem utilitário

Papéis          Coleção Semantic    ──▶ semantic.tokens.json        ──▶ --primary, bg-primary
semânticos      action/primary/bg       alias para o primitivo          valor: action.primary.bg

Marca, tema     Modos Light e Dark  ──▶ resolver DTCG               ──▶ :root, .dark
e modo          temas (sobrescrita)     marca × tema × modo             [data-brand], [data-theme]

Contrato do     Button: altura 7x,  ──▶ system/components/Button/   ──▶ @layer design-context
componente      raio md, Label MD 2     tokens.json + spec.md           sobre data-variant/size
                                                ▲                               │
                                                └──── auditoria: o que não ─────┘
                                                      fecha volta ao Design Context
```

A única camada que o shadcn não tinha onde receber era o contrato do componente. Ela entra como uma camada CSS acima dos utilitários do Tailwind, presa aos atributos que o componente já renderiza.

## Passo a passo do trabalho em Design

O trabalho de Design termina quando cada decisão tem nome, valor por marca/tema/modo e regra de uso. Tela pronta não é o critério. A ordem abaixo evita retrabalho: cada passo só depende dos anteriores.

1. **Defina os eixos de variação antes de qualquer cor.** Liste as marcas (ex.: Marca A, Marca B), os temas (ex.: padrão, alto contraste, sazonal) e os modos (light, dark). Escreva para cada eixo o que ele pode mudar. Exemplo: marca muda paleta, tipografia e raio; modo muda só a cor; tema muda contraste e ênfase.
2. **Monte os primitivos por marca.** Uma coleção por marca (ou um modo por marca numa coleção “Brand”), com paleta em escalas de 0 a 900, família tipográfica, escala de tamanho de fonte, escala de espaço, raios, bordas e opacidades. Primitivo não tem papel: `grey/900` é só um valor. Todas as marcas têm **os mesmos nomes** de primitivo; só os valores mudam.
3. **Desenhe os papéis semânticos uma vez para todo o sistema.** Uma coleção “Semantic” com papéis por parte de componente: `surface/bg-base`, `text-color/paragraph`, `action/primary/bg`, `action/primary/on-label`, `negative/bg`, `hover/container`, `disabled/opacity`, `focus/focus`. Cada papel aponta para um primitivo, nunca para um valor solto. Escreva a regra de uso na descrição da variável e restrinja o escopo (só texto, só borda, só fundo).
4. **Resolva modos e temas no próprio papel.** Light e Dark são modos da coleção semântica: o papel não muda, muda o primitivo para onde ele aponta. Tema funciona igual: um modo adicional ou uma coleção de sobrescritas que troca só os papéis afetados. Se um tema exigir um papel novo, o papel entra no sistema para todas as marcas.
5. **Feche estados como papéis, não como ajustes de tela.** Hover, pressed, focus, disabled e selected viram tokens (`hover/primary-action`) ou camadas com regra (`hover/container` = componente a 80%, `disabled/opacity` = 48%). Foco precisa de cor **e** largura. No estudo, a falta da largura de foco foi a única classe do shadcn que ficou sem token.
6. **Registre o contrato de cada componente.** Para cada componente do Design System, registre: anatomia (partes e nomes), variantes por intenção (Primary, Secondary, Tertiary, Negative), tamanhos, estados e as medidas, sempre ligadas a tokens. Exemplos: altura = `size/7x`, padding = `spacing/3x`, raio = `border-radius/md`, tipografia = estilo Label MD 2. Se um valor não existe na escala, a escala ganha o valor ou o componente muda; valor solto não entra.
7. **Diga o que o componente não tem.** Lacunas também são decisão: “sem tamanho pequeno”, “sem variante outline”, “Loading = composição com spinner”. É isso que permite ao agente distinguir falta de decisão de erro de mapeamento.
8. **Valide a combinação, não a tela.** Troque marca × tema × modo no arquivo e confira contraste e legibilidade dos pares papel/fundo. Um par que falha (no estudo, `action/secondary/on-label` sobre `action/secondary/bg` dava 1,3:1) é corrigido no papel, nunca na tela.
9. **Publique para o Design Context.** Exporte as variáveis (DTCG), os estilos de texto e de efeito, e escreva o contrato de cada componente no repositório do Design Context. Daí em diante, o que vale é o repositório.

| Peça de Design | Pergunta que responde | Quem pode mudar |
| --- | --- | --- |
| Primitivos da marca | Quais valores esta marca tem? | Time de marca |
| Papéis semânticos | Para que serve cada cor, espaço e estado? | Design System |
| Modos e temas | Qual valor o papel assume neste contexto? | Design System |
| Contrato do componente | Como este componente é medido e se comporta? | Design System, com o time do componente |
| Telas | Como os componentes se combinam aqui? | Times de produto, usando só os níveis acima |

## Como o Design vira Design Context

Cada peça do Figma vira um arquivo de dados com o mesmo nome e a mesma hierarquia. A tradução é 1:1: o Design Context não reinterpreta, só torna a decisão legível por agentes.

| No Figma | No Design Context | Formato |
| --- | --- | --- |
| Coleção de primitivos, por marca | `brands/<marca>/tokens/primitives.tokens.json` | DTCG 2025.10 |
| Coleção semântica, modo Light | `system/tokens/semantic.tokens.json` | DTCG, alias para primitivos |
| Coleção semântica, modo Dark (e cada tema) | `system/tokens/semantic.dark.tokens.json` (só o que muda) | DTCG, sobrescritas |
| Estilos de texto | `system/tokens/typography.tokens.json` | token `typography` composto |
| Estilos de efeito | `system/tokens/elevation.tokens.json` | token `shadow` |
| Componente (medidas, variantes, estados) | `system/components/<Nome>/<Nome>.tokens.json` | DTCG, alias para semânticos e escalas |
| Componente (intenção, anatomia, lacunas) | `system/components/<Nome>/<Nome>.spec.md` | Markdown com MUST / SHOULD |
| Combinação marca × tema × modo | `system/tokens/design-context.resolver.json` | Resolver DTCG 2025.10 |

**Regras de tradução que o estudo usou:**

- O caminho do token é o nome canônico: `action/primary/[on] label` vira `action.primary.on-label`; espaços viram hífen.
- A descrição da variável vai para `$description`. O escopo (TEXT\_FILL, STROKE\_COLOR) e o nome original vão para `$extensions.com.figma`, para o agente respeitar o escopo e o QA rastrear a origem.
- Cor com opacidade (`hover/outline` = grey/900 a 8%) fica registrada como mistura, com a origem em `$extensions`. No CSS ela vira `color-mix()`.
- Dois caminhos não podem gerar o mesmo nome em código. `component.button.icon-size` e `component.button-icon.size` virariam a mesma variável CSS; o grupo do Button Icon foi registrado como `icon-button`.

**O resolver é o que torna o sistema multimarca.** Ele declara os conjuntos (semântico, tipografia, elevação, componentes) e os modificadores (marca, tema, modo), e a ordem em que são aplicados:

```json
{
  "version": "2025.10",
  "modifiers": {
    "brand": { "contexts": { "marca-a": ["brands/marca-a/..."], "marca-b": ["brands/marca-b/..."] } },
    "theme": { "contexts": { "padrao": [], "alto-contraste": ["semantic.hc.tokens.json"] } },
    "mode":  { "contexts": { "light": [], "dark": ["semantic.dark.tokens.json"] } }
  },
  "resolutionOrder": ["brand", "semantic", "typography", "elevation", "components", "theme", "mode"]
}
```

Com esse arquivo, “Marca B, alto contraste, dark” é uma consulta, não uma cópia do sistema. Os contratos de componente ficam antes de tema e modo e apontam para escalas e papéis, nunca para valores: o raio do Button segue a escala de raio da marca, e a cor dele segue o papel no modo ativo.

## Como funciona o token mapping para o shadcn

O agente faz o de-para em dois níveis e grava o resultado num único CSS gerado. Os arquivos de `components/ui/` são só lidos. O agente é uma skill (`mapear-tokens-shadcn`) com três scripts: o gerador do tema, o leitor dos componentes e a auditoria.

### Os dois níveis do de-para

| Nível | O que o shadcn já tem | O que o agente liga | Exemplo |
| --- | --- | --- | --- |
| Valores (tokens) | variáveis CSS (`--primary`, `--accent`) e escalas do Tailwind (`--spacing`, `--radius-md`, `--text-sm`) | papel ou escala do Design Context | `--primary: var(--action-primary-bg)` |
| Componente (contratos) | atributos renderizados (`data-slot`, `data-variant`, `data-size`) | decisão do contrato do componente | `[data-slot="button"][data-size="default"] { height: var(--component-button-height) }` |

O primeiro nível troca o valor por trás de cada nome; `bg-primary` continua `bg-primary`. O segundo cobre o que token não diz, como a altura de um botão: a classe `h-9` continua no arquivo, mas o valor que chega à tela é o do contrato.

### Passo a passo

1. **Ler o uso, não o nome.** O agente lê os componentes e anota onde cada nome aparece. O papel de um nome do shadcn é definido pelo uso. Exemplo: `accent` só aparece em `hover:bg-accent` de outline e ghost, então o papel dele é “camada de hover sem fundo próprio”. Por isso ele aponta para `hover.outline`, e não para uma cor de destaque.
2. **Preencher o vocabulário.** Cada variável do shadcn aponta para um papel semântico, respeitando o escopo: um `*-foreground` só recebe papel de texto ou ícone. Exemplos: `primary` → `action.primary.bg`, `muted-foreground` → `text-color.description`, `destructive` → `negative.label`, `ring` → `focus.focus`. Variável sem papel equivalente (charts, sidebar) fica em `unmapped`.
3. **Preencher as escalas.** O nome da escala do Tailwind fica e o valor muda. A base do `--spacing` passa a ser `shape.spacing.half` (4px), e assim `h-8` = 32px = `size.4x`. `text-sm` → `font-size.2xs` (14px); `rounded-md` → `border-radius.default`; `shadow-sm` → `elevation.level-1`.
4. **Preencher o de-para de componentes.** Para cada componente com contrato: variantes (`default` → Primary, `secondary` → Secondary, `ghost` → Tertiary, `destructive` → Negative, `outline` → sem equivalente), tamanhos (`default` → Button, `icon` → Button Icon, demais → sem equivalente) e uma lista de regras. Cada regra diz: nesta variante, tamanho, estado ou parte, esta propriedade CSS recebe este token. Exemplo: `{ "variant": "ghost", "state": "hover", "set": { "background-color": "{component.button.tertiary.hover-bg}" } }`.
5. **Resolver marca × tema × modo.** O gerador executa o resolver DTCG para cada combinação pedida pelo produto. O resultado são árvores de tokens resolvidas, em que cada alias sabe para onde aponta.
6. **Gerar o CSS.** O CSS sai em camadas: primitivos (sem utilitário) → semânticos por modo (`:root`, `.dark`) → vocabulário do shadcn → escalas do Tailwind (`@theme inline`) → camada `@layer design-context` com os contratos. A última camada é declarada depois das do Tailwind e por isso vence as classes do componente. Uma regra sem variante ou tamanho vale só onde o de-para não é nulo: `outline` e `size=sm` ficam com o desenho do shadcn e as cores do Design Context.
7. **Auditar classe a classe.** O leitor de componentes extrai do `cva` a base, cada variante e cada tamanho, e de cada função a parte (`alert-title`, `alert-description`). Também traduz o prefixo de cada classe (`hover:`, `[&>svg]:`, `has-[>svg]:`) em estado, parte e condição. A auditoria cruza isso com o tema e com as regras e classifica cada classe (próxima seção).
8. **Ajustar só o adaptador.** Cada classe sem token ou só aproximada leva a uma de três saídas: outro token, outra base de escala ou uma regra de contrato. Se nenhuma resolve sem quebrar outra classe, a lacuna vai para o Design. O componente nunca é editado.

### Multimarca no código

Cada produto tem um adaptador, e a marca é um parâmetro dele. Trocar de marca regenera o CSS com outros primitivos; vocabulário, escalas e contratos continuam iguais, porque apontam para papéis. Para várias marcas no mesmo app, o gerador deve emitir um bloco por marca (o estudo implementa uma marca só; este é o próximo passo) (`[data-brand="marca-b"]`) com os primitivos dela, e os papéis passam a resolver dentro do bloco. Tema segue a mesma lógica, com `[data-theme="…"]` e só os papéis que mudam.

### O custo conhecido

A camada de contratos também vence utilitários passados via `className` no produto: `<Button className="h-12">` não muda a altura de um Button mapeado. Isso é intencional, porque medida de componente é decisão de Design. Se o produto precisar dessa saída, ela deve ser explícita (outra camada, documentada), nunca uma edição do componente.

## Auditoria e portão

A auditoria responde, para cada classe do componente original e no contexto em que ela aparece, de onde vem o valor que chega à tela. O portão diz o que fazer com cada resposta.

| Marca | Significa | O que fazer |
| --- | --- | --- |
| ◆ contrato | uma decisão do componente substitui o valor da classe | nada |
| ✓ token | a classe resolve para um token do Design Context | nada |
| ◐ parcial | o contrato cobre só parte dos contextos (ex.: o gap do Button, mas não o do Button Icon) | decidir se a parte que falta precisa de decisão |
| ≈ estado | o shadcn calcula o valor (cor a 90%, opacidade 50%) e nenhum contrato o substitui | comparar com o token de estado; criar regra de contrato ou aceitar |
| ○ sem decisão | a classe está numa variante ou tamanho que o Design não tem (ex.: `size=sm`) | levar ao Design: desenhar ou declarar que o produto não usa |
| ✗ sem token | contexto mapeado, e não há token nem contrato para o valor | parar: o Design Context ganha o valor ou o produto aceita a diferença |

O portão tem três saídas:

- **Segue:** tudo é ◆ ou ✓.
- **Segue e registra:** há ≈ ou ◐ próximos do que o Design define. O agente registra no adaptador e abre um relatório de lacuna.
- **Para e propõe:** há ✗, ou ○ numa variante que o produto usa, ou fechar a diferença exigiria editar o componente. A decisão volta para a pessoa responsável.

**Resultado no estudo (Button e Alert do shadcn, sem alteração):**

|  | Só tokens | Tokens + contratos |
| --- | --- | --- |
| ◆ contrato | — | 44 |
| ✓ token | 60 | 31 |
| ◐ parcial | — | 1 |
| ≈ estado | 14 | 5 |
| ○ sem decisão | — | 5 |
| ✗ sem token | 9 | 1 |

O que sobrou é falta de decisão de Design. O Figma não define foco nem erro: são os 5 ≈ e o único ✗, a largura do anel de foco. Também não tem `outline` nem os tamanhos `xs`, `sm` e `lg`: são os 5 ○.

## Exemplo completo: o Button do Figma ao shadcn

A mesma decisão, “o botão principal tem 56px de altura e fundo da ação primária”, atravessa sete passos sem que ninguém digite 56 ou #171717 fora da marca.

**1. No Figma (Core Web).** Component set Button, variante Primary. Altura ligada a `size/7x`, padding a `spacing/3x`, raio a `border radius/md`, texto no estilo Label MD 2, fundo em `action/primary/bg`.

**2. Primitivos da marca** (`brands/marca-a/tokens/primitives.tokens.json`):

```json
{ "shape": { "size": { "7x": { "$type": "dimension", "$value": { "value": 56, "unit": "px" } } } },
  "colors": { "grey": { "900": { "$type": "color", "$value": { "hex": "#171717" } } } } }
```

**3. Papel semântico** (`semantic.tokens.json`, com sobrescrita em `semantic.dark.tokens.json`):

```json
{ "action": { "primary": { "bg": { "$type": "color", "$value": "{colors.grey.900}" } } } }
```

**4. Contrato do componente** (`system/components/Button/Button.tokens.json`):

```json
{ "component": { "button": {
    "height": { "$type": "dimension", "$value": "{shape.size.7x}" },
    "primary": { "bg": { "$type": "color", "$value": "{action.primary.bg}" } } } } }
```

**5. De-para no produto** (`design-context.adapter.json`):

```json
{ "vocabulary": { "primary": { "token": "action.primary.bg" } },
  "components": { "button": {
    "selector": "[data-slot=\"button\"]",
    "variants": { "default": "primary", "ghost": "tertiary", "destructive": "negative", "outline": null },
    "sizes": { "default": "button", "icon": "icon-button", "sm": null },
    "rules": [
      { "size": "default", "set": { "height": "{component.button.height}" } },
      { "variant": "default", "set": { "background-color": "{component.button.primary.bg}" } } ] } } }
```

**6. CSS gerado** (`app/globals.css`, nunca editado à mão):

```css
:root  { --colors-grey-900: #171717; --action-primary-bg: var(--colors-grey-900);
         --component-button-height: var(--shape-size-7x); }
.dark  { --action-primary-bg: var(--colors-grey-200); }
:root, .dark { --primary: var(--action-primary-bg); }
@layer design-context {
  [data-slot="button"]:is([data-variant="default"], …)[data-size="default"] { height: var(--component-button-height); }
  [data-slot="button"][data-variant="default"] { background-color: var(--component-button-primary-bg); }
}
```

**7. O componente do shadcn, intacto:**

```tsx
const buttonVariants = cva("… rounded-md text-sm font-medium …", {
  variants: { variant: { default: "bg-primary text-primary-foreground hover:bg-primary/90", … },
              size: { default: "h-9 px-4 py-2 has-[>svg]:px-3", … } } })
// renderiza data-slot="button" data-variant={variant} data-size={size}
```

`bg-primary` agora resolve para `action.primary.bg`; `h-9` continua na classe, mas a camada de contratos entrega 56px. No navegador, o Button default mede 56px de altura, padding 24, raio 16 e texto 16/500. No hover vai a 80% de opacidade, no disabled a 48%, como no Figma. Trocar a marca muda `#171717` e, se a escala da marca mudar, o 56. Os passos 3, 4, 5 e 7 não mudam; o 6 é regenerado.

## Erros comuns e checklist

| Erro | Sintoma | Correção |
| --- | --- | --- |
| Componente ou tela apontando para primitivo de cor | troca de modo ou de marca quebra a tela | apontar para o papel semântico |
| Valor solto no componente (36px numa escala de 8) | a auditoria marca ✗ | a escala ganha o valor, ou o componente usa um passo da escala |
| Mapear pelo nome, não pelo uso (`accent` = cor de destaque) | hover do ghost com a cor errada | ler onde o shadcn usa o nome antes de mapear |
| Editar `components/ui/*.tsx` para “bater com o Figma” | atualização do shadcn vira merge manual; a decisão some do Design Context | regra de contrato no adaptador |
| Inventar medida para variante que o Design não tem | Design System paralelo no código | deixar ○ e levar ao Design |
| Dois tokens gerando o mesmo nome em código | um valor sobrescreve o outro em silêncio | renomear no contrato; o gerador recusa a colisão |
| Estado sem decisão (foco sem largura) | ✗ ou ≈ que nunca fecham | o Design decide o estado como papel ou regra |
| Alias declarado só em `:root` | papel não muda num `.dark` aninhado | o gerador repete aliases onde o modo muda |

**Checklist antes de publicar uma mudança de Design:**

- [ ] Todo valor de componente aponta para um token de escala ou de papel.
- [ ] Todo papel novo tem valor em todas as marcas, temas e modos, e regra de uso na descrição.
- [ ] Estados (hover, pressed, focus, disabled) estão decididos, inclusive a largura do foco.
- [ ] O contrato do componente diz o que ele não tem (variantes, tamanhos, partes).
- [ ] Contraste dos pares papel/fundo conferido em cada combinação.

**Checklist antes de aceitar o mapeamento no produto:**

- [ ] `components/ui/` idêntico à versão do shadcn instalada.
- [ ] Tema e mapa regenerados pelo agente, sem edição manual.
- [ ] Auditoria sem ✗; cada ≈, ◐ e ○ registrado no adaptador ou num relatório de lacuna.
- [ ] Medido no navegador em pelo menos uma marca, nos modos light e dark.

O estudo que validou este doc (tokens convertidos, contratos, skill, adaptador, CSS gerado e auditoria) ainda está fora do repositório, em avaliação. Quando for aprovado, a skill entra em `skills/` e os contratos em `system/components/`.
