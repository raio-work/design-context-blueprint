# system/components/

## Por que existe

Cada componente precisa de um **contrato** que um agente consiga seguir sem ver o componente desenhado: para que ele serve, de que partes é feito, quais estados e variações existem, quais combinações são proibidas, como funciona no teclado e no leitor de tela, e qual é a API.

É o que substitui a página de componente na ferramenta de protótipo.

## Estrutura

```text
components/
└── <Componente>/              # PascalCase, espelha o nome no código
    └── <Componente>.spec.md   # contrato (kind: component)
```

Template: [`_meta/templates/component.spec.md`](../../_meta/templates/component.spec.md). Quando houver código, a pasta do componente no pacote de código espelha esta.

## Regras

- Um componente por pasta, um contrato por componente.
- MUST listar variações permitidas **e** proibidas.
- MUST declarar comportamento de teclado e acessibilidade.
- Componente novo passa pelo portão "Para e propõe" (ver `ops/gate.md`).
