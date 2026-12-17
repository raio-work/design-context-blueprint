# skills/

## Por que existe

Nem toda tarefa de design cabe em "leia o contexto e construa". Algumas são procedimentos repetíveis: aplicar o tom de voz a um texto, gerar uma tela a partir de uma jornada, revisar acessibilidade, criar um registro novo no formato certo. [Agent Skills](https://agentskills.io/) empacotam esses procedimentos num `SKILL.md` que o agente carrega sob demanda, sem inflar o contexto de toda tarefa.

## Estrutura

```text
skills/
└── <nome-da-skill>/      # kebab-case, verbo + objeto, em português
    ├── SKILL.md          # instruções (front matter name + description)
    └── ...               # arquivos de apoio opcionais (exemplos, scripts)
```

Template: [`_meta/templates/SKILL.md`](../_meta/templates/SKILL.md).

## Skills disponíveis

| Skill | Para quê |
| --- | --- |
| [`analisar-desafio`](analisar-desafio/SKILL.md) | Reunir insumos, mostrar lacunas e sugerir investigações |
| [`analisar-interface`](analisar-interface/SKILL.md) | Examinar uma interface existente e listar atritos com evidência |
| [`montar-briefing-design`](montar-briefing-design/SKILL.md) | Compilar o que se sabe em hipóteses com métricas |

As três apoiam [`ops/discovery.md`](../ops/discovery.md). Funcionam sozinhas e em qualquer ordem.

## Skills previstas

| Skill | Para quê |
| --- | --- |
| `aplicar-tom-de-voz` | Revisar ou escrever texto na voz da marca |
| `gerar-tela` | Compor uma tela com componentes e tokens existentes, respeitando o portão |
| `revisar-acessibilidade` | Checar uma tela ou componente contra `guidelines/accessibility.md` |
| `criar-registro` | Criar um registro novo a partir do template certo |
| `reportar-lacuna` | Abrir um relatório de lacuna quando o contexto não cobre o caso |

## Regras

- Uma skill MUST ler o Design Context, nunca duplicar regras dele. Se a regra muda no registro, a skill continua certa.
- A `description` diz quando usar a skill, em uma frase.
