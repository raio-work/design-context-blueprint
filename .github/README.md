# .github

## Por que existe

É onde as regras de governança do Design Ops viram mecanismo do GitHub: quem precisa aprovar o quê (CODEOWNERS), como uma proposta é apresentada (templates de PR) e como uma lacuna é reportada (templates de issue).

## O que tem aqui

| Arquivo | Para quê |
| --- | --- |
| `CODEOWNERS` | Donos por pasta. Na v0, só placeholders |
| `pull_request_template.md` | Template padrão de PR |
| `PULL_REQUEST_TEMPLATE/proposta-de-contexto.md` | Proposta de mudança em Marca, Experiência ou DS (trilha 1) |
| `PULL_REQUEST_TEMPLATE/processo-ops.md` | Mudança no processo de Design Ops |
| `ISSUE_TEMPLATE/relatorio-de-lacuna.md` | Gap report: o contexto não cobre um caso |
| `ISSUE_TEMPLATE/brief-de-exploracao.md` | Brief de uma exploração (trilha 2) |

Para usar um template de PR específico, adicione `?template=proposta-de-contexto.md` à URL de criação do PR.

## O que ainda não tem

- `workflows/`: CI para lint de registros, validação DTCG, contraste WCAG e geração de saídas. Fica para depois da v0.
- Proteção de branch exigindo aprovação dos donos: entra quando o CODEOWNERS tiver times reais.
