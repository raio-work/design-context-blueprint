# Design Ops para Design Agêntico

Dec 16, 2026 · @Alexander Arrebola

> **Documento de orientação, não registro.** Este doc explica e justifica a base, mas não governa: só registros com `authority: current` governam. Fonte oficial a partir da v0.1.2 do blueprint: este arquivo. Ver [docs/README.md](README.md).

## Versão e escopo

**v0.1.3 · rascunho inicial (embrião).** Este é o documento oficial de Design Ops do projeto, par do [Agent-Ready Design Context v0.2.0](design-context.md). O Design Context diz **o que** está decidido e onde mora; este doc diz **como** o time estuda, explora, propõe e aprova mudanças, e como o produto é construído a partir dessas decisões.

O doc se divide em duas trilhas, cada uma com suas boas práticas:

- **Trilha 1. Quem cuida do Design Context:** donos de Marca, Concept, Guidelines e Design System, que evoluem as decisões.
- **Trilha 2. Quem consome o Design Context:** designers e times que constroem e iteram jornadas de produto no dia a dia.

Versionamento: [SemVer](https://semver.org/lang/pt-BR/) aplicado ao texto. Enquanto a versão for 0.x, regras podem mudar sem aviso de compatibilidade. Mudança de regra sobe o MINOR (0.2.0); correção de redação sobe o PATCH (0.1.1). A 1.0.0 marca o primeiro uso em um produto real.

## O que muda

No processo serial, a decisão mora num arquivo de protótipo que passa de mão em mão e é reinterpretado a cada etapa. No ambiente agêntico, a decisão mora no Design Context, e toda exploração e construção lê dele.

*Diagram: Do arquivo que passa de mão em mão ao contexto que governa (antes e agora · processo serial e as duas trilhas)*

O handoff deixa de existir como etapa: quem constrói e o agente que ajuda leem as mesmas decisões. A trilha 2 consome o contexto e, quando precisa de um padrão novo, devolve uma proposta para a trilha 1.

|  | Processo serial | Ambiente agêntico |
| --- | --- | --- |
| Onde mora a decisão | No arquivo de protótipo | Em registro `current` no Design Context |
| Papel do protótipo | Referência para o código | Ilustração e prova, descartável |
| Handoff | Etapa com specs e anotações | Substituído pelo contexto compartilhado e pelo PR |
| Quem aprova | Informal, na reunião de revisão | Dono da camada (contexto) ou do código (produto), por PR |
| Padrão novo | Surge no arquivo e é copiado | Passa pelo portão e vira proposta antes de existir |

## Princípios de operação

Sete regras valem para as duas trilhas. Tudo o que vem depois detalha uma delas.

1. **Decisão é contexto aprovado no GitHub, não artefato visual.** Rascunho visual, protótipo ou tela gerada servem para ilustrar e testar. Só um registro `current` no Design Context, aprovado por PR, governa.
2. **O dono do assunto decide.** Cada camada (Marca, Concept, Guidelines, Design System) tem donos de design (design owners) declarados no CODEOWNERS do repositório. Aprovação nunca é inferida de merge, de silêncio ou de uso.
3. **Testar com o que existe antes de criar.** Toda exploração de produto usa componentes e tokens reais. Padrão novo só nasce depois de provado que os existentes não resolvem.
4. **Todo ambiente está conectado ao Design Context.** Canvas, ferramenta de geração ou IDE recebem o mesmo contexto: MCP, AGENTS.md, Skills ou DESIGN.md gerado. Ninguém explora com uma cópia desatualizada.
5. **O agente sabe onde parar.** O AGENTS.md diz o que segue sem revisão e o que exige uma proposta na trilha 1 antes de continuar.
6. **Tudo é rastreável.** Mudança de contexto ou de produto entra por branch e PR, com link para a exploração e a evidência que a motivou. A exploração é arquivada, nunca apagada, para que esse link continue valendo.
7. **Processo na medida.** Cada ritual existe para destravar uma decisão. Se não destrava, sai.

## Antes das trilhas: discovery

Quando o problema ainda não está claro, vale investigar antes de propor uma mudança ou gerar interface. A base traz orientações e skills para isso, e não uma etapa obrigatória: quem já tem uma hipótese segue direto para a trilha.

- **Trazer o desafio** ([`ops/framing.md`](../ops/framing.md)): separar pedido, sintoma e causa, e avaliar o que já se sabe.
- **Investigar** ([`ops/discovery.md`](../ops/discovery.md)): escolher a investigação pela lacuna e transformar suposições em hipóteses com métricas.
- **Skills de apoio:** `analisar-desafio`, `analisar-interface` e `montar-briefing-design`.

A base guarda só o método. Pesquisa, dados e briefs preenchidos ficam com o time de produto, e as perguntas de cada contexto são definidas com o cliente.

## Trilha 1. Estudo e evolução do Design Context

Qualquer mudança de Marca, Concept, Guidelines ou Design System vira uma proposta escrita, submetida por PR e revisada pelo dono do assunto. Um rascunho visual ou protótipo fora do código ilustra a proposta, mas não é a decisão.

**Gatilhos** que abrem um estudo nesta trilha:

- Uma exploração da trilha 2 bateu no portão do AGENTS.md (ver seção "Portão do AGENTS.md").
- Um relatório de lacuna (gap report) de agente ou de pessoa mostra que o contexto não cobre um caso.
- Pesquisa, dado de uso ou auditoria (acessibilidade, marca) aponta um problema.
- Nova marca, rebrand ou novo produto no ecossistema.

**Fluxo:**

1. **Estudar.** Explorar com o meio que fizer sentido (canvas, Stitch, código efêmero). Gerar duas ou três direções antes de escolher. Nada aqui governa.
2. **Escrever a proposta.** Um PR no repositório do Design Context com: o registro novo ou alterado em `draft`, os tokens DTCG afetados e, se a mudança atravessa camadas, um registro de decisão em `decisions/` com racional, alternativas descartadas e evidência (links do estudo, teste, dados).
3. **Revisar.** O dono da camada revisa e responde de três formas: aprova, pede mudanças ou deixa considerações para uma próxima rodada. O CI valida schema, links, DTCG e contraste antes da revisão humana.
4. **Promover.** Com aprovação, o registro vira `current` e o anterior, quando existe, vira `archived` com o substituto indicado.
5. **Distribuir.** O CI regenera as saídas (DESIGN.md por marca, llms.txt, índice do AGENTS.md, respostas do MCP) e publica uma entrada no changelog do contexto.

**Quem revisa o quê** (detalhe da governança no Design Context, seção 3.5):

| Camada | Exemplos de mudança | Revisor obrigatório |
| --- | --- | --- |
| Marca | Paleta de marca, voz, logo, tokens primitivos | Dono da marca |
| Concept | Visão, look & feel, fluxos-chave | Dono do concept (design) |
| Guidelines | Princípios, acessibilidade, usabilidade, UX writing, estados | Dono de guidelines (design) |
| Design System | Token semântico, componente, padrão, template, mural | Dono do DS (design) + engenharia quando há código |
| Entre camadas | Mudança que afeta duas camadas ou mais | Donos de todas as camadas afetadas |

## Trilha 2. Estudo e evolução de jornadas de produto

Toda exploração de jornada usa componentes e tokens reais do Design System, conectada ao Design Context, qualquer que seja a ferramenta. Isso evita criar padrões novos "a priori", antes de testar com os que já existem.

Há dois modos de trabalho, e o time pode usar os dois:

|  | Design to code | Design in code |
| --- | --- | --- |
| O que é | O designer cria um artefato visual (à mão, com agente ou com ferramenta) e um processo agêntico o transforma em código | O designer cria e itera o produto direto no código |
| Ferramentas típicas | Figma (biblioteca do DS + [MCP](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/) e Code Connect), [Stitch](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/), Lovable | IDE + LLM (Claude Code, Cursor) ou ferramenta com canvas que escreve no repositório |
| Como se conecta ao Design Context | Biblioteca de componentes sincronizada com o código, DESIGN.md gerado da marca, MCP do DS | MCP do DS, AGENTS.md do repositório do produto, Skills |
| Saída | Artefato visual + PR de código gerado pelo processo agêntico | Branch e PR no repositório do produto |
| Conta no GitHub | Não precisa | Precisa (ver seção "GitHub como fonte da verdade") |
| Melhor para | Divergir rápido, comparar direções lado a lado, incluir quem não usa código | Perguntas de comportamento, estado, dados reais e performance |

**Fluxo comum aos dois modos:**

1. **Começar pela pergunta.** Qual jornada, qual hipótese, como saber se deu certo. Pedir duas ou três direções antes de convergir.
2. **Explorar com o que existe.** O agente da ferramenta lê o Design Context e compõe com componentes e tokens existentes.
3. **Passar pelo portão.** Quando a exploração precisa de algo que o contexto não tem, o AGENTS.md diz se dá para seguir ou se é preciso parar e abrir uma proposta na trilha 1.
4. **Testar cedo.** O protótipo funcional vai para teste com usuário antes do refinamento.
5. **Entregar por PR.** A construção segue como PR para a pessoa responsável pelo código do produto, com link para a pergunta e a evidência.
6. **Arquivar a exploração.** Depois do merge, protótipos e rascunhos são arquivados como evidência, e o link no PR continua funcionando. Ninguém constrói a partir deles: a referência passa a ser o produto e o Design Context.

Uma exploração pode revelar que um padrão ou decisão do Design Context precisa mudar. Nesse caso ela vira um gatilho da trilha 1, e o PR de produto espera a decisão ou segue com o padrão atual, conforme o portão.

## Portão do AGENTS.md

O próprio Design Context instrui o agente de qualquer ferramenta sobre o que pode seguir e o que precisa de revisão na trilha 1. A instrução mora no AGENTS.md (padrão aberto da [Agentic AI Foundation](https://openai.com/index/agentic-ai-foundation/); usamos o nome `AGENTS.md`, no plural, como o padrão) e é gerada a partir dos registros, para nunca divergir deles.

Três níveis, do mais livre ao mais restrito:

| Nível | Quando se aplica | O que o agente faz |
| --- | --- | --- |
| **Segue** | Compor telas com componentes, variantes e tokens semânticos existentes; texto dentro das regras de voz; padrão existente aplicado a uma jornada nova | Constrói sem pedir revisão de contexto. O PR de produto segue o fluxo normal |
| **Segue e registra** | Uso de variante permitida, mas incomum; ajuste local de layout dentro do grid; caso que o contexto não cobre, mas não contraria nenhuma regra | Constrói e abre um relatório de lacuna (como o `gap-report` do [Astryx](https://github.com/meta/astryx/blob/main/AGENTS.md)) para os donos avaliarem |
| **Para e propõe** | Componente ou padrão novo; token novo ou valor cru (cor, espaço, raio fora dos tokens); mudança de comportamento ou acessibilidade de componente; contrariar uma regra MUST ou MUST NOT; mudança de marca ou voz | Interrompe e avisa a pessoa. Ela abre uma proposta na trilha 1 ou volta a usar o que existe |

Esboço do trecho no AGENTS.md (a escrever na v0.2.0 com o repositório real):

```markdown
## Antes de criar algo novo
- Use apenas registros com `authority: current`.
- PARE e peça uma proposta de design antes de: criar componente ou padrão,
  usar valor fora dos tokens, alterar comportamento/acessibilidade de componente,
  contrariar regra MUST/MUST NOT, alterar marca ou voz.
- SIGA e registre lacuna (`gap-report`) quando o contexto não cobre o caso
  mas nenhuma regra é contrariada.
- SIGA sem revisão ao compor com componentes, variantes e tokens existentes.
```

## GitHub como fonte da verdade de Design

O GitHub guarda a verdade de design: o repositório do Design Context para as decisões e os repositórios de produto para a construção. Quem precisa de conta depende do papel e do modo de trabalho.

| Papel | Conta no GitHub | Onde trabalha | Como entrega | Quem revisa |
| --- | --- | --- | --- | --- |
| Dono de decisão (Marca, Concept, Guidelines, DS) | Sim, pessoal, com chave SSH e token próprios | Repositório do Design Context | Branch + PR da proposta; também revisa PRs da sua camada | Outro dono da mesma camada ou das camadas afetadas |
| Designer em design to code | Não precisa | Ferramenta visual conectada ao Design Context | Artefato visual; um processo agêntico gera o código e abre o PR, com link para o artefato e crédito ao designer | Responsável pelo código do produto |
| Designer em design in code | Sim, pessoal | Repositório do produto, via IDE + LLM ou ferramenta com canvas | Branch em seu nome; PR quando pronto | Responsável pelo código do produto |
| Responsável pelo código do produto | Sim | Repositório do produto | Revisa, aprova ou pede mudanças | (não se aplica) |

**Convenções propostas:**

- **Branch em nome da pessoa:** `<usuario-github>/<jornada-ou-registro>-<descricao-curta>`, por exemplo `ana-souza/checkout-confirmacao-pix`. Branches curtas, um assunto por branch.
- **PR pequeno e explicado:** o que muda, a pergunta que motivou, link para a exploração e a evidência, e se houve passagem pelo portão do AGENTS.md.
- **Revisão automática pelos donos:** o arquivo [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) pede revisão aos donos de cada pasta, e a proteção da branch principal exige essa aprovação. Ele vale para qualquer arquivo, não só código. Os donos de design entram como times do GitHub (por exemplo \`@org/design-owners-marca\`). O Astryx usa um arquivo próprio, \`DESIGNOWNERS\`, mas o GitHub não o reconhece: o bloqueio do merge depende de automação customizada. Por isso usamos o mecanismo nativo e o nome "design owners" nos times.

**Credenciais (segurança básica):**

- Uma [chave SSH Ed25519](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) por pessoa e por máquina.
- Tokens de acesso [fine-grained, com data de expiração](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), limitados aos repositórios necessários. É a recomendação do próprio GitHub.
- Autenticação em dois fatores obrigatória na organização.
- Token e chave nunca são compartilhados, nem colados em prompt de agente ou em arquivo do repositório.

**Onboarding:** sessões práticas em grupo para criar conta, chave, token e o primeiro PR. A Valtech UK fez isso em sessões semanais com designers ([Valtech, nov/2026](https://valtechdesign.substack.com/p/figma-github-and-the-changing-toolkit)). A meta não é formar engenheiros, é dar autonomia no dia a dia e clareza sobre quando pedir ajuda.

## Boas práticas de Ops por público

O que Design Ops recomenda a cada público, além das regras das trilhas.

### Para quem cuida do Design Context

- **Escrever registros que o agente consegue seguir:** presente do indicativo, regras com força declarada (MUST, SHOULD), exemplo e contraexemplo, sem histórico de projeto ([rubrica do Astryx](https://github.com/meta/astryx/blob/main/docs/contributing/spec-writing.md); [Smashing, dez/2026](https://smashingmagazine.com/2026/12/how-make-design-system-documentation-ai-ready/)).
- **Uma decisão por PR,** com racional e evidência. O formato de registro de decisão (ADR) aplicado a design system reduziu o tempo de onboarding na Thoughtworks ([Tech Radar](https://www.thoughtworks.com/en-us/radar/techniques/design-system-decision-records)).
- **Revisar dentro de um prazo combinado.** PR parado empurra o time para atalhos fora do contexto.
- **Triar lacunas com frequência.** Cada relatório de lacuna vira proposta, regra nova no AGENTS.md ou "não faremos", com resposta registrada.
- **Manter o portão calibrado.** Se muitos casos param sem necessidade, o portão está rígido demais; se padrões paralelos aparecem nos produtos, está frouxo.
- **Medir se o contexto funciona,** com testes em que um agente gera telas a partir da base (os "vibe tests" do Astryx).
- **Versionar e comunicar.** Changelog a cada mudança `current`; registro arquivado sempre aponta o substituto.

### Para quem consome o Design Context

- **Começar pela pergunta e por duas ou três direções.** A IA gera muitas variações da mesma premissa; o trabalho é questionar a premissa ([Valtech](https://valtechdesign.substack.com/p/figma-github-and-the-changing-toolkit); [estudo HAIEXPLORE](https://arxiv.org/html/2512.18388v1)).
- **Escolher a fidelidade pela pergunta.** Direção pede rascunho; comportamento pede código. Fidelidade visual não é qualidade de design ([NN/g](https://www.nngroup.com/articles/vague-prototyping/)).
- **Compor antes de criar.** Esgotar componentes e variantes existentes antes de pedir um padrão novo ([Brad Frost](https://bradfrost.com/blog/post/agentic-design-systems-in-2026/)).
- **Registrar a lacuna em vez de contornar.** Valor cru, componente copiado e estilo local criam um segundo sistema escondido.
- **Nunca editar saídas geradas** (DESIGN.md, índices). Mudança de contexto vai pela trilha 1.
- **Testar cedo com usuário,** aproveitando que o protótipo já funciona ([Design Buddies](https://designbuddies.substack.com/p/the-new-design-process-2026-edition)).
- **Arquivar a exploração depois do merge.** O produto e o Design Context são as referências; o protótipo não.

### Para o próprio time de Design Ops

- **Operar como orquestração:** cuidar do "design OS" (Design Context, ferramentas, pipeline, portão), com processo na medida ([Fin, out/2026](https://verifiedinsider.substack.com/p/from-operating-to-orchestrating-the)).
- **Rituais mínimos:** crítica de design semanal sobre direções da trilha 2; triagem de lacunas com os donos; onboarding de GitHub por turma.
- **Indicadores a definir na v0.2.0:** tempo até a revisão de PR de contexto, lacunas abertas por camada, PRs de produto que pararam no portão, adoção de componentes nos produtos.

## Onde Ops guarda suas decisões

As regras e decisões de Design Ops moram no mesmo monorepo do Design Context, na pasta `ops/`, com o time de Design Ops como dono no CODEOWNERS. O critério é o mesmo do Design Context: separar repositório só quando dono, visibilidade ou ciclo de release divergem, e nenhum dos três diverge aqui.

Três razões para ficar junto:

- **O processo está acoplado ao contexto.** O portão do AGENTS.md, os templates de PR, o CODEOWNERS e os workflows de CI já vivem nesse repositório. Com Ops ao lado, uma mudança de regra e sua aplicação entram no mesmo PR.
- **O agente lê as duas coisas juntas.** O que pode seguir e o que precisa parar é gerado a partir de `ops/` para o AGENTS.md, como as outras saídas.
- **Uma única fonte da verdade de design.** Quem cuida e quem consome procuram em um lugar só.

```text
design-context/
├── ops/
│   ├── README.md            # visão geral e versão deste doc
│   ├── principles.md        # princípios de operação
│   ├── tracks/
│   │   ├── context.md       # trilha 1
│   │   └── product.md       # trilha 2
│   ├── gate.md              # fonte do trecho gerado no AGENTS.md
│   ├── github.md            # papéis, branches, credenciais
│   ├── practices.md         # boas práticas por público
│   ├── rituals.md
│   ├── metrics.md
│   └── decisions/           # OPS-001, OPS-002... (formato ADR)
└── .github/                 # aplicação das regras: CODEOWNERS, templates de PR, workflows
```

Os registros de `ops/` seguem o mesmo front matter e os mesmos status (`draft`, `current`, `archived`) do resto do repositório, com `kind: process`. Os repositórios de produto não copiam essas regras: recebem o AGENTS.md gerado.

Quando separar: se um mesmo time de Ops passar a atender vários Design Contexts (por exemplo, organizações diferentes), `ops/` vira um repositório próprio, publicado como pacote versionado que cada Design Context consome.

## Pendências para a v0.2.0

- [ ] Definir o prazo de revisão de PR por camada.
- [ ] Decidir quem opera o processo agêntico do design to code: uma conta de serviço (bot) ou uma pessoa de engenharia, e como o designer recebe crédito no PR.
- [ ] Escolher as ferramentas oficiais de cada modo e como cada uma se conecta ao Design Context (MCP, DESIGN.md, Code Connect).
- [ ] Escrever o trecho real do AGENTS.md com os três níveis do portão e testar com um agente.
- [ ] Definir onde ficam briefs e evidências de exploração: issues, uma pasta `explorations/` sem autoridade, ou os dois.
- [ ] Definir como pessoas sem conta no GitHub (marca, conteúdo, produto) propõem mudanças na trilha 1.
- [ ] Fechar os indicadores de Design Ops e como coletá-los.

## Referências

- Projeto: [Agent-Ready Design Context v0.2.0](design-context.md) · [Explorar decisões de design sem protótipo](https://claude.ai/artifact/11uZTg8g7zDQqbMzEwuLoz) (pesquisa que embasa este doc)
- Referências agênticas: [Astryx, AGENTS.md](https://github.com/meta/astryx/blob/main/AGENTS.md) · [Astryx, rubrica de escrita](https://github.com/meta/astryx/blob/main/docs/contributing/spec-writing.md) · [AGENTS.md / Agentic AI Foundation](https://openai.com/index/agentic-ai-foundation/) · [Stitch e DESIGN.md](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/) · [Atlassian, DESIGN.md](https://www.atlassian.com/blog/how-we-build/atlassians-design-md-is-here-what-we-learned-testing-portable-design-context-in-practice) · [Figma, agentes no canvas](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/)
- Processo e Design Ops: [Brad Frost, Agentic design systems in 2026](https://bradfrost.com/blog/post/agentic-design-systems-in-2026/) · [Valtech, Figma, GitHub and the changing toolkit](https://valtechdesign.substack.com/p/figma-github-and-the-changing-toolkit) · [Design Buddies, The new design process](https://designbuddies.substack.com/p/the-new-design-process-2026-edition) · [From operating to orchestrating (Fin)](https://verifiedinsider.substack.com/p/from-operating-to-orchestrating-the) · [Thoughtworks, Design system decision records](https://www.thoughtworks.com/en-us/radar/techniques/design-system-decision-records) · [NN/g, Vague prototyping](https://www.nngroup.com/articles/vague-prototyping/) · [HAIEXPLORE, arXiv](https://arxiv.org/html/2512.18388v1) · [Smashing, AI-ready documentation](https://smashingmagazine.com/2026/12/how-make-design-system-documentation-ai-ready/)
- GitHub: [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) · [Chaves SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) · [Tokens de acesso](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) · [SemVer pt-BR](https://semver.org/lang/pt-BR/)
