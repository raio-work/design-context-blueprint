# system/tokens/

## Por que existe

Tokens são a parte **normativa** do Design Context: o valor exato que um agente deve usar. Prosa explica o porquê, mas quando prosa e token divergem, o token vence. Usar o padrão aberto [DTCG 2025.10](https://www.designtokens.org/tr/2025.10/) garante que qualquer ferramenta consiga ler os tokens sem depender de um software de design.

## Cadeia de tokens

```text
primitivo (por marca)        →  semântico (por papel)          →  componente
brands/<marca>/tokens/          system/tokens/                    system/tokens/
primitives.tokens.json          semantic.tokens.json              component.tokens.json
color.blue.600                  color.action.primary              button.background.primary
```

- **Primitivos** são crus e não têm significado de uso. Ficam na marca.
- **Semânticos** dão papel ao valor (`color.action.primary`, `space.inset.md`). É o nível que produto e agentes usam.
- **Componente** amarra um semântico a uma parte de um componente. Só quando o componente precisa de um ajuste próprio.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `semantic.tokens.json` | Tokens semânticos, com aliases para primitivos |
| `semantic.dark.tokens.json` | Sobrescritas do modo escuro |
| `component.tokens.json` | Tokens de componente |
| `design-context.resolver.json` | [Resolver DTCG](https://www.designtokens.org/tr/2025.10/resolver/): combina marca × modo |

## Regras

- MUST seguir DTCG 2025.10 (`$value`, `$type`, `$description`; aliases com `{grupo.token}`).
- MUST usar a extensão `.tokens.json` (e `.resolver.json` para o resolver).
- SHOULD dar `$description` a todo token semântico, dizendo quando usar.
- Na v0 os arquivos estão vazios de valores. O resolver aponta para uma marca placeholder (`marca-referencia`) que será criada em `brands/`.
