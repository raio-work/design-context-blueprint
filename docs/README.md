# docs/

## Por que existe

Os registros da base dizem **o que vale**, sem histórico nem pesquisa. Mas alguém precisa explicar **por que a base é assim**: de onde vieram as camadas, o formato dos registros, a governança e o processo. Esta pasta guarda os documentos que orientam a construção e a evolução do Design Context.

Eles são **documentos de orientação, não registros**: não têm `authority` e não governam. Quando um doc e um registro `current` divergem, o registro vence e o doc é atualizado.

A partir da v0.1.2 do blueprint, **estes arquivos são a fonte oficial** dos dois documentos. Eles evoluem aqui, por mudanças versionadas como qualquer outra parte da base.

## Documentos

| Documento | Versão | Objetivo |
| --- | --- | --- |
| [Agent-Ready Design Context](design-context.md) | 0.2.0 | Define **o que** é a base e como ela se organiza: quais assets agentificar em cada camada (Marca, Concept, Guidelines, Design System, Produto), por que o nome "Design Context", como o Astryx e outras referências organizam decisões, e a arquitetura e as regras de governança recomendadas. É a referência para a estrutura deste repositório |
| [Design Ops para Design Agêntico](design-ops.md) | 0.1.3 | Define **como** a base evolui e é consumida: as duas trilhas (quem cuida e quem consome o Design Context), princípios de operação, o portão do AGENTS.md, papéis e convenções de controle de versão, boas práticas e pendências. É a referência para a pasta [`ops/`](../ops/) |
| [Token mapping: do design multimarcas ao shadcn](token-mapping.md) | 0.1.0 | Mostra **como** uma decisão chega à lib de código: o passo a passo em Design para multimarcas, temas e modos, a tradução para o Design Context (DTCG, resolver, contratos de componente) e o de-para que um agente faz para o shadcn/ui sem editar os componentes, com auditoria classe a classe. É a referência para skills de mapeamento para bibliotecas |

O Design Context e o Design Ops são pares: o Design Context diz o que está decidido e onde mora; o Design Ops diz como o time estuda, propõe e aprova mudanças.

## Relação com o resto da base

```text
docs/design-context.md  ──orienta──▶  README.md, AGENTS.md, estrutura das camadas, _meta/
docs/design-ops.md      ──orienta──▶  ops/ (registros de processo), templates de proposta
docs/token-mapping.md   ──orienta──▶  system/tokens/, system/components/, skills de mapeamento para libs
```

- Uma mudança de regra num doc SHOULD vir na mesma mudança que a aplica nos registros, templates ou `AGENTS.md`.
- Pesquisa nova (benchmarks, referências de mercado) entra nos docs ou em `decisions/`, nunca nos registros.

## Versionamento

Cada doc tem sua própria versão [SemVer](https://semver.org/lang/pt-BR/) na seção "Versão", com tabela de mudanças. Mudança de regra sobe o MINOR, correção de redação sobe o PATCH.
