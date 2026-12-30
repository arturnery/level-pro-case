# Level Pro

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-336791?logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-ORM-C5F74F?logo=drizzle&logoColor=black)
![LLM](https://img.shields.io/badge/LLM-Gemini%20%2B%20OpenRouter-4285F4?logo=googlegemini&logoColor=white)
![Unit](https://img.shields.io/badge/testes%20unit%C3%A1rios-743-3FB950)
![E2E](https://img.shields.io/badge/E2E-Playwright%20no%20CI-2EAD33?logo=playwright&logoColor=white)
![Código](https://img.shields.io/badge/c%C3%B3digo-fechado-6E7681)

Plataforma de uma comunidade de cripto para quem farma airdrops em várias carteiras ao mesmo
tempo: quanto foi aportado, o que precisa ser feito hoje e qual o resultado real, por projeto
e por conta. Em volta desse núcleo financeiro, a comunidade ganhou um mural de avisos escrito
com IA, operações de trade lidas de print, ranking, calendário e um painel de dados econômicos
alimentado pela API de outro projeto meu, o [EcoBot](https://github.com/arturnery/discord-eco-bot).

> **Este repositório é a vitrine do projeto, não o código.** O Level Pro é trabalho
> freelancer para a [Level Cripto](https://www.levelcripto.com.br) e está em uso pela
> comunidade, por isso o código-fonte é privado. Aqui estão o que ele faz, como foi
> construído e por quê. O código está disponível para avaliação técnica mediante
> solicitação ([contato](#contato)).

## Em números

| | |
|---|---|
| Testes unitários (Vitest) | 743 |
| Testes de ponta a ponta (Playwright, mensais no CI) | 8 |
| Tabelas no PostgreSQL | 33 |
| Telas | 34 |
| Commits | ~250, de julho a dezembro de 2026 |
| Documentação interna | `ARCHITECTURE.md` (~2.450 linhas) e `DEVLOG.md` (~4.700 linhas) |

## Testar sem instalar nada

**[Abrir a aplicação](https://level-pro-app.vercel.app)** e entrar com:

```
e-mail: demo@airdrop-tracker.app
senha:  teste@1234
```

A conta vem com projetos, lançamentos e tarefas fictícios, isolados dela. Pode criar, editar
e excluir à vontade. Nome e senha ficam travados, porque valem para todo mundo que entra pelo
mesmo login.

Sem login, a **[amostra pública](https://level-pro-app.vercel.app/conhecer)** abre o painel de mercado e o
calendário, com o resto trancado.

Para ver a IA: **Lançar com IA**, na Visão geral, com uma frase como *"retirei $70 da
Meridian na conta brave e depositei na Nebula na mesma conta"*. A conta brave não está
vinculada à Nebula nos dados de exemplo, então o segundo formulário mostra um aviso: é a
conferência da resposta do modelo funcionando.

## Demonstração

**Lançar com IA.** A frase vira formulários preenchidos, um por operação. Nada é salvo antes
da conferência, e o que a IA não conseguiu decidir aparece em branco, com um aviso.

<p>
  <img alt="Diálogo Lançar com IA com a frase: Retirei $70 da Aurora Vault na conta brave e depositei os $70 na Comet Exchange na mesma conta" src="docs/imagens/ia-1-frase.png" width="49%" />
  <img alt="Formulário Confira o lançamento 1 de 2, preenchido pela IA: projeto Aurora Vault, conta brave, tipo Retirada, valor 70 dólares, data de hoje" src="docs/imagens/ia-2-conferir.png" width="49%" />
</p>

**Visão geral.** Airdrops ganhos, exposição e resultado com ROI, e a curva do resultado ao
longo do tempo. Cada número tem uma interrogação que explica como é calculado.

<img alt="Visão geral: airdrops ganhos, exposição atual e resultado com ROI, e o gráfico do resultado ao longo do tempo" src="docs/imagens/visao-geral.png" />

**Projetos.** Busca e filtros de categoria e prioridade, com os projetos ativos prontos para
entrar no farm.

<img alt="Todos os projetos: busca, filtros de categoria e prioridade e os cards dos projetos ativos fora do farm" src="docs/imagens/projetos.png" />

**Contas.** A mesma carteira atravessando vários projetos, a visão que a planilha antiga não
conseguia dar.

<img alt="Tela de contas: seis carteiras com exposição, resultado e pendências de cada uma" src="docs/imagens/contas.png" />

**Histórico.** Tudo que foi feito, do mais recente para o mais antigo, com filtro por tipo e
por projeto.

<img alt="Histórico agrupado por dia, com filtros por tipo de lançamento e por projeto" src="docs/imagens/historico.png" />

**Avisos.** O aviso escrito pela IA a partir do anúncio do projeto, com os destaques, o alerta
de segurança, o link para o post oficial, o compartilhamento no X e o botão de lido.

<img alt="Mural de avisos: aviso do projeto Nebula com título, destaques, alerta sobre golpe, o que fazer e os botões Compartilhar no X e Marcar como lido" src="docs/imagens/avisos.png" />

**Dados econômicos.** O último resultado de cada indicador, a tendência e a leitura para cripto,
com a agenda dos próximos dados ao lado.

<img alt="Quadro de dados econômicos: indicadores de inflação e juros com resultado, minigráfico e selo favorável, desfavorável ou estável, e a lista dos próximos dados" src="docs/imagens/dados-economicos.png" />

**Treinar a IA.** Regras, textos de referência e o treino próprio do post do X. Tudo vai junto
em cada pedido, sem ajustar o modelo.

<img alt="Diálogo Treinar a IA dos avisos, com as abas Regras, Referências e Post do X e o campo para incluir uma regra" src="docs/imagens/treinar-ia.png" width="70%" />

**Avisos pendentes.** Ao entrar, o membro vê o que ainda não leu. A janela volta até ele marcar
como lido.

<img alt="Janela Você tem 1 aviso não lido, com o aviso da Nebula, o prazo e os botões Lido, Lembrar depois e Ver no mural" src="docs/imagens/avisos-pendentes.png" width="55%" />

**Post do X escolhido pela IA.** A IA escolhe título, tópicos e alerta a partir do aviso; cada
@, número e link conferido contra ele. Quem publica pode gerar de novo, voltar ao padrão ou
ensinar o que melhorar.

<img alt="Diálogo Compartilhar no X com o post escolhido pela IA: título com o @ do projeto, quatro tópicos em seta, o link e a resposta com o convite da comunidade" src="docs/imagens/post-x-ia.png" width="55%" />

## O problema de origem

A comunidade controlava o farming numa planilha onde depósito e saldo dividiam a mesma
coluna. Parece detalhe de organização e não é: torna **todo somatório incorreto**, porque
somar um aporte de US$ 100 com uma leitura de saldo de US$ 103 produz US$ 203 de nada.

Separar fluxo de caixa de foto de saldo é a decisão central do modelo de dados. O saldo
deixou de ser algo que se digita e virou resultado: só existem lançamentos datados
(aportes, rendimentos, retiradas, taxas, perdas), e todo o resto é derivado deles.

## Funcionalidades

**Airdrops (núcleo financeiro)**

- **Livro-razão por projeto e conta.** Lançamentos datados; o saldo é calculado, nunca
  digitado.
- **Lançar com IA.** Uma frase em português vira um ou mais registros preenchidos, cada um no
  formulário do seu tipo: lançamento, pontos e volume, ou airdrop recebido. A pessoa confere
  e salva pelo mesmo formulário do registro manual.
- **Aportes em token.** "1 SOL, US$ 50" calcula o preço de entrada; o aporte entra pelo valor
  em dólar lançado, sem revalorização por cotação.
- **Programas de pontos**, com evolução entre medições, para projetos que distribuem por
  pontuação.
- **Tarefas recorrentes** (diária, semanal, mensal, a cada N dias), expandidas por conta e
  calculadas na leitura, sem cron.
- **Histórico de alterações** gravado por trigger no banco, e não pelas actions: nenhum caminho
  de código esquece de registrar, e excluir um projeto não apaga o histórico dele.
- **Busca na blockchain.** Pela wallet, sugere depósitos, retiradas e volume para conferir.
- **Metas e recebimentos**, com progresso derivado dos lançamentos.
- **Todos os projetos e Farmando agora.** Destaques curados pelo admin para adicionar, e a
  carteira do que se está farmando. Sair do farm exige motivo, que vira o status.

**Mural de avisos com IA**

- **Aviso escrito pela IA.** Quem administra cola o anúncio de um projeto (ou o link do post
  no X) e a IA monta título, resumo, o que fazer, prazo e link oficial. O rascunho pode ser
  ajustado em conversa antes de publicar.
- **Nada inventado sobrevive.** Link, @ do projeto e prazo só ficam se estiverem no texto
  colado. Link falso é o golpe mais comum em airdrop, então o que a IA criar é descartado com
  aviso.
- **Treinar a IA.** Regras de estilo, correções feitas nos rascunhos, os últimos avisos
  aprovados e textos de referência escolhidos por quem publica entram como memória da IA.
- **Modelos exclusivos.** Os modelos configurados para avisos atendem só avisos; o lançamento
  por frase usa outros.
- **Lido e pendentes.** Cada membro marca o aviso como lido. Ao entrar, uma janela lista o
  que ainda não foi lido (publicado nos últimos 30 dias e com prazo em aberto), e o menu
  mostra a contagem.
- **Discord.** Cada aviso sai num canal por webhook, com envio confirmado e reenviável.

**Compartilhar no X**

- **Post do aviso escolhido pela IA.** A partir do aviso publicado, a IA escolhe chamada,
  tópicos e alerta para caber no post. Cada número, @, $ticker e link do resultado precisa
  existir no aviso; o que não passa na checagem é descartado e o post cai para o padrão.
  Comentários de quem publica viram regras do treino próprio dessa tarefa.
- **Resultado de um airdrop**, com lucro em dólar, ROI sobre o capital usado e a opinião de
  quem posta, no limite de 280 caracteres calculado na hora.
- **Arte pronta por projeto**, desenhada no navegador para copiar e colar no post: ganho da semana e últimas
  medições em pontos e volume; lucro, ROI, capital e tempo de farm no resultado.
- Sem API do X: é o link de publicação, e quem publica é a pessoa.

**Trade e comunidade**

- **Operações lidas de print.** Um modelo com visão devolve ativo, direção, entrada, stop e
  alvos; a validação recusa operação incoerente e mostra o risco/retorno de cada alvo. O
  resultado em % e em R sai do preço de saída, nunca é digitado.
- **Ranking da comunidade**, com o mesmo número da Visão geral de cada membro.
- **Calendário** de lives, avisos, prazos e tarefas, com recorrências calculadas na leitura, e os dados
  econômicos dos EUA, que se atualizam com a página aberta quando um resultado é esperado.
- **Agendar com IA.** Uma frase como "live toda terça às 20h" abre o formulário preenchido para
  conferir. O prompt leva a tabela dos próximos 14 dias, para o modelo consultar em vez de
  calcular a data.
- **Dados econômicos.** 22 indicadores com histórico, explicação e leitura favorável,
  desfavorável ou mista. O resumo do cenário é um rascunho da IA revisado por quem administra,
  e cada um fica no histórico, com um placar contra o Bitcoin depois de 1, 7 e 30 dias.
- **Painel de mercado**, com nove fontes públicas buscadas no servidor e guardadas em cache, para
  caber na cota gratuita mesmo no pior caso. Cada bloco falha sozinho.
- **Amostra pública**, sem login: área nova nasce trancada, e um teste recusa página ou ação
  sem verificação de sessão.

**Conta e administração**

- Cadastro com aprovação manual; cada pessoa enxerga apenas os próprios dados.
- Recuperação de senha por fila de administração, sem serviço de e-mail transacional.
- Suporte com contexto: o relato leva a tela de origem, a versão e quem enviou.

## Stack

| Camada | Escolha | Versão |
|---|---|---|
| Framework | Next.js (App Router, Server Components, Server Actions) | 16.2 |
| UI | React | 19.2 |
| Linguagem | TypeScript, modo `strict` | 5 |
| Banco | PostgreSQL serverless (Neon) | |
| ORM | Drizzle | 0.45 |
| Validação | Zod | 4.4 |
| Autenticação | Auth.js, Credentials + JWT | 5 |
| Estilo | Tailwind CSS + shadcn/ui (Radix) | 4 |
| Gráficos | Recharts | 3.10 |
| LLM | Gemini e OpenRouter, pela API de chat compatível com a OpenAI, sem SDK | |
| Testes | Vitest e Playwright | 4.1 / 1.65 |
| CI e hospedagem | GitHub Actions e Vercel | |

## Arquitetura

Três fronteiras, cada uma com um mecanismo que a torna difícil de furar sem querer.

```mermaid
flowchart TB
    subgraph cliente["Navegador"]
        V["Views e formulários<br/>(Client Components)"]
    end

    subgraph servidor["Servidor"]
        P["app/ (Server Components)"]
        A["actions/<br/>toda escrita"]
        Q["db/queries/<br/>toda leitura"]
        L["lib/<br/>funções puras"]
    end

    DB[("PostgreSQL<br/>33 tabelas")]
    IA["Provedores de LLM<br/>Gemini e OpenRouter"]
    ECO["API do EcoBot<br/>dados econômicos"]
    EXT["Discord (webhook)<br/>X (link de publicação)"]

    P -->|Dataset pronto| V
    V -->|Server Actions| A
    P --> Q
    A -->|valida com Zod| L
    Q -->|agrega com| L
    A --> DB
    Q --> DB
    A -->|texto mínimo, sem ids nem carteiras| IA
    A --> EXT
    P -->|chave só no servidor| ECO

    style L fill:#1f6feb,color:#fff
    style DB fill:#336791,color:#fff
```

1. **Nenhum componente fala com o ORM.** Leitura passa por `db/queries`, escrita por
   `actions/`.
2. **Todo arquivo de banco começa com `import "server-only"`.** Um import acidental no
   cliente vira erro de build, em vez de vazar a string de conexão no bundle.
3. **`lib/` não conhece a origem dos dados.** São funções puras de `(Dataset, ...) => X`.
   Isso rendeu duas vezes: trocar fixtures em memória por PostgreSQL alterou um único arquivo
   já existente, e a atualização otimista reusou sem mudança uma função escrita meses antes.

## Decisões técnicas e trade-offs

### Saída de LLM é entrada não confiável

A IA aparece em seis lugares (lançamento e agenda por frase, leitura de print, aviso, post do X
e resumo econômico),
e a regra é a mesma em todos: **a IA sugere, uma função pura confere, a pessoa aprova.**

- **Conferência campo a campo.** No lançamento, cada campo é checado contra os dados reais de
  quem usa. Conta não vinculada ao projeto, data impossível ou nome parecido (mas não exato)
  viram campo em branco com aviso, nunca a sugestão inteira recusada.
- **Checagem de fatos contra a fonte.** No aviso e no post do X, todo link, @, $ticker e
  número do resultado precisa estar no texto de origem. Número exige fronteira de dígito: um
  bug real deixou "3" passar por estar dentro de "300", e hoje há teste para isso.
- **O provedor recebe o mínimo.** Projetos e contas viajam como apelidos (`P1`, `C2`).
  Nenhum id interno, carteira ou e-mail sai do servidor.
- **Sem formulário paralelo.** A sugestão abre o mesmo formulário do registro manual e salva
  pela mesma Server Action e pelo mesmo schema Zod.

**Trade-off:** um clique de conferência a mais em cada uso. Num livro-razão, um campo errado
em silêncio distorce resultado e ROI dali em diante; o clique é barato perto disso.

### Resiliência medida, não presumida

No plano gratuito do Gemini, a mesma frase levou de 2 a 58 segundos, e num mesmo minuto
quatro de sete modelos estavam travados ou devolvendo 503. Esperar um modelo travado para só
depois tentar outro gastava o prazo inteiro no modelo errado.

A chamada virou uma disputa: modelos de dois provedores consultados ao mesmo tempo, vence a
primeira resposta **utilizável**, e os outros são cancelados.

| Falha | Reação |
|---|---|
| Rede, 5xx, "alta demanda", corpo vazio ou cortado | Passageira: segunda rodada depois de 2 s |
| Cota esgotada, chave recusada, modelo descontinuado | Definitiva: não repete, gastaria cota |
| Resposta que não se aproveita | Perde a disputa |
| Nada em 45 s | Desiste com mensagem própria |

A linha do "corpo vazio" veio de produção: o provedor respondia 200, mandava espaços para
manter a conexão e fechava sem corpo. Isso era tratado como "resposta ruim" e não ganhava a
segunda rodada. As medições depois da disputa ficaram entre 4 e 16 segundos, onde antes havia
30 segundos de espera ou erro.

Provedor é configuração: trocar é mudar URL, chave e modelo, porque a chamada é um `fetch` no
formato da OpenAI. Foi assim que o projeto saiu do DeepSeek planejado para Gemini e depois
ganhou o OpenRouter, sem mexer no código que conversa com o modelo.

### IA que aprende sem fine-tuning

"Treinar a IA" não ajusta pesos de modelo. É memória montada no prompt a cada pedido: regras
de estilo, correções feitas em rascunhos, os últimos avisos aprovados e até 4 textos de
referência, cortados para caber.

A memória é separada por tarefa (aviso e post do X), porque uma regra de tom para o mural não
serve para 280 caracteres. E os modelos dos avisos são exclusivos dessa tarefa.

**Trade-off:** o prompt cresce com a memória, por isso há tetos de quantidade e de tamanho.
Em troca, qualquer modelo novo herda o treino na hora, e quem publica vê e apaga o que a IA
está usando.

### Custo sob controle numa demonstração pública

A senha da conta demo está publicada, e cada pedido custa na chave de quem mantém o projeto.
A Server Action recusa acima de 30 pedidos por pessoa em 24 horas **e** de 300 no total: só o
limite individual deixaria várias contas somarem sem teto. O pedido é contado antes da
chamada, porque erro em laço também custa.

### Dinheiro em inteiros, nunca em ponto flutuante

Valores são inteiros de centavos; `0.1 + 0.2 !== 0.3` acumula erro em dezenas de lançamentos.
Pontos usam inteiros escalados por 10⁴ e **um tipo separado** do de dinheiro: o compilador
recusa somar pontos com dólares.

### ROI sobre o capital parado

O denominador é o que está depositado agora, não a soma histórica: reciclar os mesmos $50 em
dois projetos não pode dobrar a base. E o capital nunca fica negativo. Depositar 50, render 10
e sacar 60 daria `10 ÷ -10 = -100%` para quem teve ganho; base menor ou igual a zero devolve
`null` e a tela mostra só o resultado em dólar.

### O banco recusa dados impossíveis

| Regra | Como é garantida |
|---|---|
| Excluir projeto leva lançamentos, tarefas e metas | `ON DELETE CASCADE` |
| Uma medição de pontos por dia | `UNIQUE` + `ON CONFLICT` |
| Movimento exige par projeto×conta válido | Chave estrangeira **composta** |
| Um "lido" por membro e aviso | Chave primária composta |

Validação na aplicação vale para o que a aplicação escreve; a do banco vale também para o
script, o console e o engano.

### Ocorrências calculadas na leitura, sem cron

Tarefas recorrentes, lives quinzenais e a janela de avisos pendentes são calculadas quando a
tela é lida. Um job que não roda deixa o dia sem tarefas em silêncio; recalcular não tem
estado a perder.

### Segurança: autorização dentro da ação

- **Login que não revela quem tem conta.** Senha errada, e-mail inexistente e conta não
  aprovada devolvem a mesma recusa, e a senha é processada mesmo sem usuário, para o tempo de
  resposta não denunciar.
- **Limite de tentativas que não vira oráculo.** Conta-se o e-mail tentado, exista ele ou
  não, e a recusa por bloqueio é idêntica à de senha errada.
- **Conta demo blindada no servidor.** `is_demo` bloqueia troca de nome e senha na Server
  Action, não escondendo botão.
- **Auditoria de isolamento executável.** Um script dispara contra o banco os mesmos `UPDATE`
  e `DELETE` das ações com o id de outro usuário, escrito para não corromper nada mesmo se
  achar o furo. A auditoria antes do lançamento achou três defeitos; dois vinham de supor que
  a pessoa chega pela tela certa. Toda função exportada de `"use server"` é alcançável por
  requisição direta.

### Dois bancos, escolhidos por argumento

Produção e desenvolvimento são branches distintos no Neon, e desenvolvimento não recebe
cópia de produção (que guarda e-mails e hashes de terceiros). Scripts escolhem o alvo por
`--producao`, nunca editando `.env`. Antes de migração ou mudança de cálculo, um backup do
banco de produção roda primeiro: nem o rollback da Vercel nem o git alcançam o banco.

### Entrada manual primeiro, blockchain como sugestão

O registro manual é a base: o sistema funciona inteiro sem depender de nada externo. A busca
na blockchain veio depois, com a mesma regra da IA: ela **sugere**, e a pessoa confere antes de
salvar. A pessoa informa a wallet, o sistema lê as transferências (Alchemy, em BSC, Base e
Robinhood Chain) e propõe depósitos, retiradas e volume, com data e valor em dólar. A wallet só
sai do servidor quando a pessoa pede a busca, e o que já foi importado não entra duas vezes.

**Trade-off:** cobre só três redes, e classificar uma transação pelo que entrou e saiu erra
casos como o troco de um depósito, que parecia uma troca. Por isso nada entra sozinho.

### A leitura do dado econômico é regra, não IA

A aba Dados econômicos diz se um resultado é favorável para cripto. Pedir isso a um modelo
daria respostas diferentes para o mesmo número. A leitura é uma função pura: compara com a
previsão do mercado ou, sem ela, com o valor anterior. Emprego e atividade são sempre
"mistos", porque um número fraco pode antecipar corte de juros e também indicar economia pior.

A IA entra só na redação do resumo: recebe os números com a leitura já decidida, resposta com
número que não está nos dados é descartada, e um administrador revisa antes de publicar.

**Trade-off:** a conferência garante que o número existe, não que está no lugar certo. Num
teste, o modelo trocou uma data e passou. O pedido mudou para agrupar os dados por dia, e a
revisão humana continua obrigatória.

### O placar não deixa reescrever o passado

Para saber se os resumos acertam, cada um é publicado com um cenário (favorável, misto ou
desfavorável) e comparado com o Bitcoin 1, 7 e 30 dias depois. O cenário sai da mesma regra dos
indicadores, sem escolha manual, e não muda depois de publicado: trocar já sabendo o resultado
faria o placar mentir. Só o texto pode ser corrigido.

O preço é lido do histórico da corretora no minuto exato, quando alguém abre a página. Medir
atrasado dá o mesmo número, então não há tarefa agendada para falhar.

**Trade-off:** o Bitcoin se move por muitos motivos, e poucos resumos dizem pouco. Por isso a
porcentagem só aparece com 20 medições; antes disso, a tela mostra a contagem.

## Testes e CI

- **743 testes unitários (Vitest)** sobre o que quebra em silêncio: aritmética de dinheiro e
  pontos, agregação financeira, recorrência, schemas, a conferência das respostas da IA e a
  disputa entre provedores com `fetch` simulado (modelo travado, sobrecarregado, lixo antes
  da resposta certa, prazo estourado).
- **8 testes de ponta a ponta (Playwright)** num Chrome de verdade: login, cadastro até o
  depósito aparecer no capital, aviso com IA (ajuste, publicação, treino, post do X) e a
  janela de pendentes do membro.
- **No CI, a cada push:** typecheck, lint, unitários e build. O E2E roda uma vez por mês e sob
  demanda, porque leva minutos e falhava sem defeito em máquina lenta. Ele sobe um Postgres
  descartável com um tradutor do protocolo HTTP do Neon na frente, e uma IA falsa, sem chave
  nem cota. O primeiro uso já achou um defeito real: em telas de notebook, a barra lateral
  cortava o botão de sair.

Vários testes existem porque um bug aconteceu, e ficam como especificação executável do caso.

## Estrutura do código

```
app/              Rotas. Server Components por padrão
  (app)/          Área autenticada: sessão, navegação e janela de pendentes
  entrar/         Login, cadastro, recuperação, espera por aprovação
actions/          Server Actions: toda escrita passa por aqui
db/
  schema.ts       33 tabelas (Drizzle), com cascatas e FKs compostas
  queries/        Toda leitura e agregação
lib/              Funções puras, testáveis sem banco
  money.ts        Aritmética monetária em centavos
  finance.ts      Fórmulas de resultado, exposição e ROI
  recurrence.ts   Datas devidas de tarefas recorrentes
  perguntar-ia.ts Disputa entre provedores, prazos e classificação de falha
  escolher-alvos.ts  Quais modelos atendem cada tarefa
  post-x-ia.ts    Pedido e checagem de fatos do post do X
components/       Telas, diálogos e shadcn/ui
e2e/              Playwright, com IA falsa
scripts/          Seed, backup, auditoria e reparos, com escolha de ambiente
tests/            Vitest
```

## Roadmap

- [ ] **Medir o acerto da IA:** quantas sugestões são salvas sem edição, por tipo. É o número
      que diria se uma troca de modelo melhorou ou piorou.
- [ ] **Exportar todos os dados** pela interface, num formato legível fora daqui.
- [ ] **Importação da planilha antiga por CSV**, com prévia e gravação transacional.
- [ ] **Idioma e formato de moeda selecionáveis** (português e inglês).
- [x] Painel de mercado.
- [x] Testes de ponta a ponta no CI.

## O que aprendi

**O que protege é a conferência, não o prompt.** A primeira frase real com duas operações
voltou como lista solta e com nomes no lugar dos apelidos pedidos, e o sistema respondeu "não
entendi" para uma resposta correta. O conserto foi aceitar o que o modelo de fato devolve e
conferir cada campo contra os dados reais.

**Disponibilidade de API gratuita não é um número.** Escolher pelo tempo médio teria escolhido
o modelo errado, porque não há tempo médio: a mesma chamada variou de 2 a 58 segundos. A
resposta foi perguntar a mais de um provedor ao mesmo tempo e medir de novo.

**Classificar a falha importa tanto quanto tratá-la.** O erro de produção da IA não era falta
de retentativa, era uma falha passageira (corpo vazio) classificada como resposta ruim, e por
isso nunca chegava à segunda rodada.

**Falhar em silêncio é pior que falhar.** Uma tarefa criada com o campo de conta vazio ia para
o banco sem ocorrências e não aparecia em lugar nenhum, nem para ser apagada. O bug não
estava no `if`, estava em ter escolhido não avisar.

**Código difícil de testar costuma estar no lugar errado.** A regra daquele bug vivia numa
Server Action e exigiria banco para testar. Movida para uma função pura, ganhou seis casos em
minutos.

**Transformações do Zod não são idempotentes.** Validar no cliente, enviar o resultado
transformado e revalidar no servidor dá "expected string, received number". A correção foi
enviar o objeto bruto; sete testes fixam o comportamento.

**Todo bug vira regra.** Mantenho um catálogo dos defeitos que já aconteceram, com a causa e a
regra que evita a classe inteira, e o leio antes de escrever código. Os dois bugs da IA
citados acima entraram nele.

## Contato

**Artur Matoso Nery**, desenvolvedor Full Stack

Projeto entregue como freelancer para a [Level Cripto](https://www.levelcripto.com.br), para
quem também desenvolvi a landing page da plataforma. O código-fonte está disponível para
avaliação técnica mediante solicitação. Disponível para novos projetos e oportunidades.

- Portfólio: [arturnery.vercel.app](https://arturnery.vercel.app/)
- LinkedIn: [artur-matoso-nery](https://www.linkedin.com/in/artur-matoso-nery-84a4971a9/)
- GitHub: [github.com/arturnery](https://github.com/arturnery)
- E-mail: arturnery1997@gmail.com
