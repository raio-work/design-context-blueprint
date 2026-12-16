# ops/ · Design Ops

## Por que existe

O Design Context diz **o que** está decidido. Esta pasta diz **como** o time estuda, explora, propõe e aprova mudanças, e como o produto é construído a partir dessas decisões. Ela mora no mesmo repositório porque o processo está acoplado ao contexto: o portão do AGENTS.md, os templates de PR e o CODEOWNERS vivem aqui, e uma mudança de regra entra no mesmo PR que a sua aplicação.

Documento de origem: [Design Ops para Design Agêntico v0.1.1](https://claude.ai/artifact/5BbUSrGFPZJh3DDTVhCWMp). Os arquivos abaixo são a versão em registros desse documento, todos em `draft` até os donos serem definidos.

## Duas trilhas

- **Trilha 1. Quem cuida do Design Context:** donos de Marca, Experiência e DS, que evoluem as decisões ([`tracks/context.md`](tracks/context.md)).
- **Trilha 2. Quem consome o Design Context:** designers e times que constroem e iteram jornadas de produto ([`tracks/product.md`](tracks/product.md)).

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `principles.md` | Sete princípios de operação |
| `tracks/context.md` | Trilha 1: estudo e evolução do Design Context |
| `tracks/product.md` | Trilha 2: estudo e evolução de jornadas de produto |
| `gate.md` | Portão do AGENTS.md (fonte do trecho gerado) |
| `github.md` | Papéis, branches, CODEOWNERS e credenciais |
| `practices.md` | Boas práticas por público |
| `rituals.md` | Rituais mínimos |
| `metrics.md` | Indicadores de Design Ops |
| `decisions/` | Decisões de processo (OPS-NNN) |

## Regras

- Registros com `kind: process`, mesmo front matter e mesmos status do resto da base.
- Repositórios de produto não copiam estas regras: recebem o AGENTS.md gerado.
- Dono: time de Design Ops (placeholder no CODEOWNERS).

## Pendências da v0.2.0

- [ ] Prazo de revisão de PR por camada.
- [ ] Quem opera o processo agêntico do design to code (bot ou pessoa) e como o designer recebe crédito.
- [ ] Ferramentas oficiais de cada modo e como se conectam (MCP, DESIGN.md, Code Connect).
- [ ] Trecho real do AGENTS.md com os três níveis do portão, testado com agente.
- [ ] Onde ficam briefs e evidências de exploração (issues, pasta `explorations/`, ou os dois).
- [ ] Como pessoas sem conta no GitHub propõem mudanças na trilha 1.
- [ ] Indicadores e como coletá-los.
