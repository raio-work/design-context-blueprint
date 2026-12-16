# _meta/schemas/

## Por que existe

Para que o front matter de todo registro seja verificável por máquina. Hoje a validação é manual; quando entrar automação, o CI valida cada `.md` com front matter contra `record.schema.json`.

## Campos

| Campo | Obrigatório | Descrição |
| --- | --- | --- |
| `kind` | sim | Tipo do registro (ver enum no schema) |
| `id` | sim | `<camada>:<caminho>`, `DEC-NNN` ou `OPS-NNN` |
| `authority` | sim | `draft`, `current` ou `archived` |
| `owners` | sim | Pessoas ou times donos (pode ser `[]` na v0) |
| `approved_by` | sim | Quem aprovou a versão `current` (`null` em draft) |
| `approved_at` | sim | Data ISO da aprovação (`null` em draft) |
| `applies_to` | sim | `[all]` ou lista de `brand:<marca>` |
| `references` | sim | Ids de registros relacionados |
| `superseded_by` | sim | Id do substituto, obrigatório quando `archived` |
| `review_triggers` | não | Situações que exigem revisar o registro |
| `verified_by` | não | Testes ou verificações que provam o registro |
