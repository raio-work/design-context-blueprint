# guidelines/states/

## Por que existe

Interfaces passam a maior parte do tempo em estados que não são o "caminho feliz". Separar estados em três origens deixa claro para o agente quem está causando a mudança e como comunicá-la, seguindo o modelo do Astryx.

| Arquivo | Origem do estado | Exemplos |
| --- | --- | --- |
| `user.md` | A pessoa | foco, hover, seleção, entrada inválida |
| `system.md` | O sistema | carregando, vazio, erro, sucesso, offline |
| `agentic.md` | Um agente | pensando, transmitindo, executando ferramenta, aguardando confirmação |
