# brands/ · Camada 1. Marca

## Por que existe

A marca é a origem de todas as outras decisões. Antes de existir interface, existe um propósito, uma personalidade, uma voz e uma identidade visual. Esta pasta guarda isso de forma que um agente consiga aplicar a marca sem ver um PDF de brandbook ou um arquivo de Figma.

Cada marca tem a sua pasta. Uma base pode ter uma marca só ou várias (multi-marcas); o Design System em `system/` é compartilhado e cada marca entra como tema.

## O que entra

| Arquivo | Conteúdo | Formato |
| --- | --- | --- |
| `<marca>/brand.md` | Propósito, posicionamento, promessa, público, atributos de personalidade | Markdown |
| `<marca>/voice.md` | Tom de voz por contexto, vocabulário próprio e proibido, exemplos certo e errado | Markdown (+ Skill de tom de voz em `skills/`) |
| `<marca>/visual-identity.md` | Logo, paleta, tipografia de marca, iconografia, ilustração, fotografia, com do e don't | Markdown |
| `<marca>/tokens/primitives.tokens.json` | Valores crus: cores, famílias tipográficas, raios assinatura | DTCG JSON |
| `<marca>/assets/` | Referências normativas (logos, exemplos) sempre com texto alternativo | Arquivos + `README.md` |
| `<marca>/DESIGN.md` | **Gerado.** Snapshot portátil da marca no formato [DESIGN.md](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md) | Não editar |

`_shared/` guarda o que vale para todas as marcas (ex.: regras comuns de co-branding).

## O que não entra

- Tokens semânticos (`color.action.primary`) e de componente: vão em `system/tokens/`.
- Visão e look & feel da experiência digital: vão em `concept/`.
- Princípios de experiência digital: vão em `guidelines/`.
- Pesquisa de marca, benchmarks e alternativas: vão em `decisions/`.

## Como criar uma marca

1. Copie a pasta [`_meta/templates/brand/`](../_meta/templates/brand/) para `brands/<marca>/` (kebab-case).
2. Troque `<marca>` nos ids do front matter.
3. Preencha com `authority: draft`.

## Regras

- Esta camada não referencia nenhuma outra (é o topo da cadeia).
- Dono: time de marca (placeholder em `_meta/governance/owners.yaml`).
