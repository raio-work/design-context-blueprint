# ops/ · Design Ops

## Por que existe

O Design Context diz **o que** está decidido. Esta pasta é a parte da governança que diz **como** a base evolui: como o time estuda, propõe e aprova mudanças nos registros, e como o produto é construído a partir deles.

Ela fica dentro do Design Context, e não num repositório à parte, porque o processo está acoplado ao contexto: o portão do AGENTS.md, os donos (`_meta/governance/owners.yaml`) e os templates de proposta vivem aqui, e uma mudança de regra entra na mesma proposta que a sua aplicação.

Documento de origem: [Design Ops para Design Agêntico v0.1.3](../docs/design-ops.md). Os arquivos abaixo são a versão em registros desse documento, todos em `draft` até os donos serem definidos.

## Duas trilhas

- **Trilha 1. Quem cuida do Design Context:** donos de Marca, Concept, Guidelines e DS, que evoluem as decisões ([`tracks/context.md`](tracks/context.md)).
- **Trilha 2. Quem consome o Design Context:** designers e times que constroem e iteram jornadas de produto ([`tracks/product.md`](tracks/product.md)).

Antes das duas, quando o problema ainda não está claro, [`framing.md`](framing.md) e [`discovery.md`](discovery.md) orientam a investigação. Não são etapa obrigatória.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `principles.md` | Sete princípios de operação |
| `framing.md` | Como trazer o desafio e avaliar o que já se tem (orientação) |
| `discovery.md` | Por onde começar e qual investigação ajuda em qual lacuna (orientação) |
| `tracks/context.md` | Trilha 1: estudo e evolução do Design Context |
| `tracks/product.md` | Trilha 2: estudo e evolução de jornadas de produto |
| `gate.md` | Portão do AGENTS.md (fonte do trecho gerado) |
| `version-control.md` | Papéis, branches, donos e credenciais (agnóstico de plataforma Git) |
| `practices.md` | Boas práticas por público |
| `rituals.md` | Rituais mínimos |
| `metrics.md` | Indicadores de Design Ops |
| `decisions/` | Decisões de processo (OPS-NNN) |

## Regras

- Registros com `kind: process`, mesmo front matter e mesmos status do resto da base.
- Repositórios de produto não copiam estas regras: recebem o AGENTS.md gerado.
- Dono: time de Design Ops (placeholder em `_meta/governance/owners.yaml`).

## Pendências da v0.2.0

- [ ] Prazo de revisão de proposta por camada.
- [ ] Quem opera o processo agêntico do design to code (bot ou pessoa) e como o designer recebe crédito.
- [ ] Ferramentas oficiais de cada modo e como se conectam (MCP, DESIGN.md, Code Connect).
- [ ] Trecho real do AGENTS.md com os três níveis do portão, testado com agente.
- [ ] Onde ficam briefs e evidências de exploração (rastreador de tarefas da plataforma, pasta `explorations/`, ou os dois).
- [ ] Como pessoas sem conta na plataforma Git propõem mudanças na trilha 1.
- [ ] Indicadores e como coletá-los.
