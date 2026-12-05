---
name: Retenção de Jogadores de Brawl Stars · Parte 1, o Coletor
tools: [Engenharia de Dados, Airflow, Raspberry Pi, Cloudflare R2]
image: /assets/proj_imgs/brawl-stars/capa-wip.jpg
description: Um coletor que acompanha, todos os dias, a mesma amostra de 10 mil jogadores de Brawl Stars pela API oficial e guarda tudo num data lake. É a base de um modelo de retenção e de uma segmentação de jogadores.
---

# Retenção de Jogadores de Brawl Stars

[![GitHub](https://img.shields.io/badge/GitHub-brawl--stars-181717?logo=github)](https://github.com/oarthurcarvalho/brawl-stars)

*Resumo: este projeto quer prever quais jogadores de Brawl Stars estão prestes a parar de jogar, entender os diferentes estilos de jogo e medir a retenção das contas novas. A API oficial do jogo, porém, só mostra o presente. Por isso, a primeira etapa foi construir um coletor que acompanha a mesma amostra de jogadores todos os dias e monta o histórico que a API não guarda. Este é o primeiro post de uma série; os detalhes técnicos de cada parte estão no README do repositório.*

## Introdução ao Problema

### O jogo

O **Brawl Stars** é um jogo de celular da Supercell, a mesma empresa do Clash of Clans e do Clash Royale, lançado mundialmente em dezembro de 2018. É gratuito para baixar e para jogar. Em cada partida, o jogador controla um personagem, chamado de **brawler**, e cada brawler tem um ataque, uma quantidade de vida e uma habilidade especial próprios, o "super". Há mais de 100 brawlers para desbloquear e evoluir.

<p align="center">
  <img src="../assets/proj_imgs/brawl-stars/jogo-celular.jpg" alt="Tela de abertura do Brawl Stars num celular" width="60%">
  <br>
  <em>Figura 1: A tela de abertura do Brawl Stars. Imagem: Supercell.</em>
</p>

A maioria dos modos é de **3 contra 3**: duas equipes de três jogadores disputam um objetivo, como juntar gemas no centro do mapa, marcar gols ou destruir o cofre da equipe adversária. Também existe o Showdown, um modo de sobrevivência em que 10 jogadores, sozinhos ou em duplas, se enfrentam até restar o último. As partidas duram poucos minutos, e cada vitória ou derrota soma ou tira **troféus**, que medem o progresso de cada jogador e de cada brawler.

<p align="center">
  <img src="../assets/proj_imgs/brawl-stars/jogo-partida.jpg" alt="Uma partida 3 contra 3 do Brawl Stars num celular" width="60%">
  <br>
  <em>Figura 2: Uma partida 3 contra 3 em que cada equipe tenta destruir o cofre da outra. O jogador controla El Primo (círculo verde), ao lado de Shelly e Spike (azuis), contra Bull, Jesse e Nita (vermelhos). Imagem: Supercell.</em>
</p>

### Por que reter jogadores

Jogos gratuitos vivem de jogadores que voltam. Como baixar e jogar não custa nada, o dinheiro vem de dentro do jogo: da venda de itens e, em muitos jogos, de anúncios. No Brawl Stars, a receita vem das compras: as gemas, que são a moeda paga do jogo, o Brawl Pass de cada temporada e as skins, que mudam o visual dos brawlers. Em qualquer um desses modelos, a conta é a mesma: um jogador que para de jogar não compra mais nada nem vê mais nenhum anúncio. Além disso, manter um jogador costuma custar bem menos do que conquistar um novo.

Por isso, para um estúdio, saber **quem está prestes a parar de jogar** vale mais do que saber quem já parou: ainda dá tempo de agir, com um evento, uma recompensa ou um ajuste de dificuldade.

### O que o projeto quer responder

- **Quem vai parar?** Um modelo de retenção que estima a chance de cada jogador sumir nas próximas semanas.
- **Que tipos de jogador existem?** Uma segmentação dos jogadores por estilo de jogo, para entender como cada grupo se comporta e quanto cada um retém.
- **Como os novatos se comportam?** As curvas de retenção D1, D7 e D30: quantas contas novas ainda jogam 1, 7 e 30 dias depois de começar.

### Quem usaria essas respostas

- **Game designers:** entender em que ponto do jogo os jogadores perdem o interesse e o que precisa mudar.
- **Produto:** acompanhar se o jogo está retendo jogadores e medir o efeito de cada atualização ou temporada.
- **Marketing e CRM:** escolher quem deve receber uma campanha de reativação antes de ir embora, em vez de falar com todo mundo.
- **Live ops:** planejar eventos e recompensas para os grupos com maior risco de abandono.

## Sobre os Dados

### A fonte: a API oficial do Brawl Stars

A Supercell, desenvolvedora do jogo, oferece uma API pública e gratuita. Com uma chave de acesso, ela entrega:

- os **rankings** de jogadores e de clubes de cada país;
- os **membros** de cada clube;
- o **perfil** de cada jogador: troféus, nível, vitórias e os mais de 100 brawlers (os personagens do jogo);
- as **últimas 25 batalhas** de cada jogador.

### O que falta: o histórico

O problema é que a API só mostra o presente. O perfil é o de hoje, e as batalhas são só as 25 mais recentes. O que a API mostra hoje é substituído amanhã, e não existe histórico.

Retenção é justamente olhar o passado: quem jogava e parou, quando parou, como jogava antes de parar. Sem histórico, não há modelo.

Por isso, o projeto começa por um coletor. Desde outubro de 2026, ele registra todos os dias o perfil e as batalhas da mesma amostra de jogadores e monta o histórico que a API não oferece.

## O Coletor

### A amostra: um estudo de coorte

Retenção é acompanhar **as mesmas pessoas** ao longo do tempo. Por isso, em vez de coletar jogadores diferentes a cada dia, o coletor segue uma amostra fixa de jogadores: um estudo de coorte. Trocar os jogadores no meio do caminho quebraria as coortes.

A amostra foi montada uma única vez. Parti dos rankings e dos clubes do topo de 10 países e olhei as batalhas de parte desses jogadores. Como cada batalha traz os outros participantes, cheguei a cerca de **180 mil candidatos**. Depois de coletar 42 mil perfis e descartar as contas-fantasma, sorteei **9.999 jogadores**.

Toda segunda-feira, o coletor também procura **contas novas** entre os participantes das batalhas e as acrescenta à amostra. Elas são as únicas em que o "dia 0" é observado, e são a base das curvas D1, D7 e D30.

### Por que não acompanhar todos os jogadores

O Brawl Stars tem milhões de jogadores, e a API devolve os dados de um jogador por chamada. Acompanhar todo mundo, todos os dias, deixaria o trabalho grande demais para um projeto como este, e nem é necessário: uma amostra bem escolhida basta para medir a retenção e treinar um modelo.

Até os 180 mil candidatos já seriam demais. São 18 vezes o tamanho da amostra final: a coleta diária de batalhas passaria de 12 minutos para mais de 3 horas, e o volume de dados chegaria a cerca de 30 GB por mês, o que esgotaria a cota grátis do armazenamento ainda no primeiro mês. Com cerca de 10 mil jogadores, a coleta termina em minutos e os dados cabem na cota grátis por meses.

### Por que três faixas de troféus

Os candidatos vieram do topo dos rankings e dos clubes, então a lista pende para jogadores experientes: quem tem menos de 20 mil troféus era menos de 10% dos perfis. Num sorteio simples, a amostra teria menos de mil iniciantes.

Só que iniciantes e veteranos se comportam de formas diferentes. Quem acabou de começar ainda está decidindo se continua no jogo, e é nesse grupo que se espera mais abandono. Quem passou dos 100 mil troféus já investiu muito tempo no jogo e tende a jogar com mais regularidade. Para que o modelo de retenção e a segmentação funcionem em todos os níveis, cada grupo precisa de jogadores suficientes.

Por isso, dividi os candidatos em três faixas de troféus, com limites escolhidos a partir da distribuição de troféus dos próprios candidatos, e sorteei o mesmo número de jogadores em cada uma:

| Faixa | Troféus | Jogadores |
|---|---|--:|
| Iniciante | abaixo de 20 mil | 3.333 |
| Intermediário | de 20 mil a 100 mil | 3.333 |
| Topo | a partir de 100 mil | 3.333 |

Com o mesmo tamanho, as três faixas podem ser analisadas separadamente e comparadas entre si.

### Arquitetura

<p align="center">
  <img src="../assets/proj_imgs/brawl-stars/coletor-arquitetura.png" alt="Arquitetura do coletor" width="100%">
  <br>
  <em>Figura 3: A API do jogo, as três rotinas no Raspberry Pi, o data lake no Cloudflare R2 e o aviso no Telegram.</em>
</p>

O coletor roda num **Raspberry Pi** em casa. Nele, o **Apache Airflow** organiza três rotinas: dispara cada uma no horário, tenta de novo quando uma tarefa falha e, se a falha continuar, manda uma mensagem no **Telegram**.

Tudo o que a API devolve é guardado **inteiro**, sem filtrar nenhum campo, no **Cloudflare R2**, um armazenamento na nuvem com 10 GB grátis. Assim, se amanhã eu precisar de um campo que hoje parece inútil, ele ainda está lá. Os arquivos ficam organizados em uma pasta por dia, um formato que o Databricks, onde acontecem as próximas etapas, lê sem configuração.

Ferramentas utilizadas:

- **Python:** as chamadas à API, com novas tentativas e coleta em paralelo.
- **Apache Airflow em Docker:** o agendamento das três rotinas, as novas tentativas e o histórico de execuções.
- **Raspberry Pi:** o computador que roda o Airflow em casa.
- **Cloudflare R2:** o data lake.
- **Telegram:** o aviso no celular quando uma rotina falha.

### Quando cada dado é coletado

<p align="center">
  <img src="../assets/proj_imgs/brawl-stars/coletor-agenda.png" alt="Agenda semanal do coletor por endpoint da API" width="100%">
  <br>
  <em>Figura 4: Em que dia e horário cada endpoint da API é chamado, e a ordem das rotinas na segunda de manhã.</em>
</p>

Cada tipo de dado tem um ritmo diferente, e a agenda segue esse ritmo:

- **As batalhas são coletadas todo dia, às 6h.** Como a API só guarda as 25 últimas, esperar mais seria perder partidas. É a rotina principal: cerca de 10 mil chamadas por dia, divididas em lotes de mil jogadores.
- **Os perfis são coletados uma vez por semana, no domingo.** Troféus, nível e brawlers mudam devagar, e uma foto semanal basta para acompanhar a evolução de cada jogador.
- **O painel e os novatos são atualizados na segunda, às 5h.** É quando o coletor consulta os rankings e os clubes e procura contas novas.

A ordem da segunda-feira foi pensada: o painel e a busca de novatos terminam antes das 6h. Assim, as contas novas já entram na coleta de batalhas do mesmo dia.

### Quando algo dá errado

Um coletor que roda todos os dias vai falhar em algum momento: a internet cai, a API fica instável. Por isso, as falhas fazem parte do desenho, e não são exceção:

- **Cada lote vira um arquivo.** Se a coleta parar no meio, a nova tentativa pula os lotes que já foram salvos e recomeça de onde parou, sem duplicar nada.
- **Um lote incompleto não é salvo.** Se menos de 90% dos jogadores de um lote responderem, o lote é descartado e a rotina tenta de novo. Assim, um dado incompleto nunca é tratado como completo.
- **Depois de duas novas tentativas, chega um aviso no celular.**

Essas regras foram testadas antes do previsto. Em 3 de novembro, a API mudou de comportamento sem aviso e passou a responder "não encontrado" para jogadores inativos havia algum tempo, uma resposta que antes só aparecia para contas apagadas. O primeiro lote do dia voltou com só 339 dos 1.000 jogadores, a trava de 90% impediu que ele fosse salvo e o aviso chegou. Perdi um dia de coleta, mas nenhum dado incompleto entrou no data lake. A correção foi tratar essa resposta como "sem batalhas recentes".

### Números Reais

| | Valor |
|---|---|
| Jogadores acompanhados | 9.999 fixos + novatos toda semana |
| Coleta diária de batalhas | ~10 mil chamadas em ~12 minutos |
| Volume no data lake | ~1,65 GB por mês |
| Custo de armazenamento | R$ 0 nos primeiros ~6 meses (cota grátis de 10 GB) |

## Próximos Passos

Um modelo de retenção precisa de semanas de histórico: com 8 semanas sai o primeiro modelo, e com 6 meses dá para validá-lo ao longo do tempo. Enquanto o histórico cresce, os próximos posts da série vão mostrar o processamento desses dados no Databricks, o modelo de retenção, a segmentação dos jogadores e as curvas dos novatos.

---
