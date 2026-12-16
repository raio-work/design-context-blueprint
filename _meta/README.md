# _meta/

## Por que existe

A base precisa de regras sobre si mesma: como um registro é escrito, que campos ele precisa ter e que palavras significam o quê. Sem isso, cada pessoa (e cada agente) escreve de um jeito e a base deixa de ser legível por máquina. O `_` no nome mantém a pasta no topo e sinaliza que ela não é uma camada de design.

## O que tem aqui

| Pasta / arquivo | Para quê |
| --- | --- |
| `templates/` | Um template por tipo de registro, para copiar |
| `schemas/` | Schema do front matter obrigatório |
| `governance/owners.yaml` | Donos por pasta, fonte única e agnóstica de plataforma |
| `adapters/` | Como ligar a base a GitHub, GitLab, Bitbucket sem mudar o núcleo |
| `glossary.md` | Nome único para cada conceito da base e do ecossistema |
