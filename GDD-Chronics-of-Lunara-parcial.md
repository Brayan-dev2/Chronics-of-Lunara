# Chronics of Lunara — GDD Parcial

> **Status:** Parcial — Discovery em andamento; não é o GDD final aprovado.  
> **Fase registrada:** Fase 1/8 — Blocos A–C concluídos; Bloco D em andamento, com puzzles e combate em turnos parcialmente definidos.  
> **Versão:** 1.22
> **Data:** 02/12/2026
> **Idioma:** Português (Brasil)  
> **Framework:** GDD-MODEL-IA v1.0.0

## Escopo deste snapshot

Este documento registra somente as decisões e direções aceitas até o ponto atual da entrevista. A direção visual confirmada é pixel art 2D em perspectiva top-down 3/4, com a imagem anexada de *OneShot* como referência de perspectiva, não como asset a reutilizar; não é isometria em losangos. A demo do Capítulo 1 será um prólogo de 15 min, com 1 puzzle, 2 combates e encontro final com o Hat of Eternity; seu foco é despertar curiosidade, mantendo a melancolia como emoção-alvo. A produção terá uma pessoa em dedicação integral, sem data de lançamento definida. Dicas do Hat, Análise em combate e meta-puzzles com o menu do Hat só entram no jogo completo, após esse encontro. **[PENDENTE]** Tipo do puzzle, tipos de inimigo, regras para limitar a demo a 2 combates e como medir os 15 min. O Bloco D está em andamento. Puzzles ambientais usam itens combinados pelo inventário; no jogo completo, meta-puzzles vinculados ao Hat acontecem dentro do jogo e contam com seu sistema de dicas; `Esc` abre um menu com `Ver dica` e `Sair`. O texto da dica do Hat só aparece após a escolha de `Ver dica`; `Sair` fecha o puzzle. Se a dica for recusada sem escolher `Sair`, Lunara e o Hat permanecem no puzzle. Ao retornar a um meta-puzzle não concluído após sair, o Hat pergunta se Lunara quer continuar de onde parou ou reiniciar o puzzle; para oferecer essa escolha, o estado parcial é mantido até o retorno. **[PENDENTE]** Entrada para recusar/fechar o menu, estado após visualizar a dica, destino ao sair, persistência entre sessões e efeito de reiniciar no inventário. Inimigos surgem aleatoriamente pelas salas, com limite de 5 por sala; o contato inicia combate, com 15% de chance de enfrentar mais de 1 inimigo. Esses encontros múltiplos podem conter 2 ou 3 inimigos, respeitando o máximo de 3 por combate. No combate por turnos, Lunara escolhe entre atacar, pedir análise ao Hat (1 turno; +40% de dano contra o inimigo analisado por 2 turnos) ou defender-se (reduz em 50% todos os ataques inimigos por 2 turnos); após a ação de Lunara, todos os inimigos agem e então o turno retorna a Lunara. Conta-se um turno somente após o ataque de todos os inimigos, não após cada ataque individual. Os efeitos não acumulam, mas podem ser renovados; ao renovar, a duração volta a 2 turnos. A Defesa protege a fase de ataques inimigos imediatamente após a escolha e a fase seguinte; a Análise só começa no próximo turno de Lunara e vale por 2 turnos ativos, descontados ao final de cada fase de ataques dos inimigos. Ao derrotar todos os inimigos, Lunara vence o combate; quando seu HP chega a 0, perde e volta ao último checkpoint. **[PENDENTE]** HP máximo e estado restaurado no checkpoint. **[PENDENTE]** Como tratar rodadas sem ataques inimigos e a reativação de Análise antes de sua expiração. A proporção entre encontros de 2 e de 3 inimigos, a ordem interna dos inimigos e as regras detalhadas de surgimento ainda precisam de especificação. Itens não decididos estão marcados como **[PENDENTE]**; requisitos do template que precisam ser tratados no GDD final estão identificados como requisitos do framework, não como decisões já aprovadas de implementação.

**Gate de aprovação:** este arquivo não substitui o Game Brief de 1 página. O GDD completo só será redigido após concluir o Discovery, preparar o Game Brief e receber aprovação explícita do usuário, conforme o processo combinado.

## Histórico de versões

| Versão | Data | Alterações |
|---|---|---|
| 1.22 | 02/12/2026 | Definida a política de assets futuros: criação pelo responsável do projeto ou com assistência de IA. Registrada a necessidade de arquivar ferramenta/termos, prompts e direitos dos insumos e de validar uso comercial por saída. |
| 1.21 | 02/12/2026 | Confirmada licença pessoal do jogo-base vinculada à plataforma/conta da loja; cada DLC paga exige o jogo-base na mesma loja/conta. Atualizados §8.2 e REQ-F-022; texto final da EULA continua pendente. |
| 1.20 | 02/12/2026 | Decidido o modelo comercial proprietário: jogo completo Premium de compra única com expansões/DLCs pagos; sem licença aberta para materiais próprios do repositório. O titular declara deter os direitos da captura de referência e autoriza sua redistribuição comercial. EULA e evidência documental detalhada ainda não anexadas. |
| 1.19 | 25/11/2026 | Confirmado o recorte da demo como prólogo de curiosidade: 1 puzzle, 2 combates e encontro final com o Hat. Substituída a proposta não aprovada de 2 puzzles; risco de não testar mecânicas do Hat registrado como escolha estratégica com validação adiada. |
| 1.18 | 25/11/2026 | Confirmadas curiosidade e melancolia como emoções-alvo e encontro com o Hat como encerramento da demo. Mecânicas do Hat (dicas, Análise e fluxo de meta-puzzles vinculado a ele) ficam para o jogo completo; sinalizado o risco de a demo não validar a USP jogável. |
| 1.17 | 25/11/2026 | Confirmado que a demo do Capítulo 1 terá duração-alvo de 15 min e incluirá puzzles, inimigos e encontros. Quantidades, critério de encerramento e método de medição ainda pendentes à época. |
| 1.16 | 25/11/2026 | Confirmada equipe de uma pessoa com dedicação integral e prazo indeterminado para a demo. Cronograma absoluto permanece pendente; escopo do Capítulo 1 deve orientar os marcos relativos. |
| 1.15 | 25/11/2026 | Confirmadas pixel art 2D e perspectiva top-down conforme referência visual de *OneShot*, não isométrica em losangos; paleta, resolução e dimensões dos sprites ainda pendentes. A imagem é apenas referência, não asset do jogo. |
| 1.14 | 25/11/2026 | Confirmado que Lunara perde o combate quando seu HP chega a 0; atualizados MEC-005, REQ-F-019 e informações da protagonista. HP máximo e restauração no checkpoint pendentes. |
| 1.13 | 25/11/2026 | Confirmadas vitória ao derrotar todos os inimigos e derrota com retorno ao último checkpoint; adicionadas REQ-F-018 e REQ-F-019. Gatilho exato da derrota e estado restaurado pelo checkpoint pendentes à época. |
| 1.12 | 25/11/2026 | Confirmado que, ao voltar a um meta-puzzle não concluído após sair, o Hat pergunta se Lunara deseja continuar de onde parou ou reiniciar; criada REQ-F-017. Persistência entre sessões e impacto do reinício no inventário pendentes. |
| 1.11 | 25/11/2026 | Confirmado o menu de `Esc` com `Ver dica` e `Sair`: a dica só aparece ao escolher `Ver dica`, e `Sair` fecha o meta-puzzle. Mantida a recusa sem saída; entrada para fechar o menu, retorno e persistência pendentes à época. |
| 1.10 | 25/11/2026 | Confirmado que Lunara e o Hat permanecem no meta-puzzle quando a dica oferecida após `Esc` é recusada; saída efetiva e fluxo após aceitar a dica ainda pendentes à época. |
| 1.9 | 25/11/2026 | Confirmado o início dos efeitos: Defesa protege a fase inimiga imediata e a seguinte; Análise começa no próximo turno de Lunara e dura 2 turnos ativos. Atualizados MEC-006/007 e REQ-F-011/014. |
| 1.8 | 25/11/2026 | Corrigida a contagem: um turno termina somente após o ataque de todos os inimigos, e não após cada ataque individual; substitui a regra registrada na v1.3. Ativação e expiração dos efeitos ainda pendentes à época. |
| 1.7 | 11/11/2026 | Definidos encontros múltiplos com 2 ou 3 inimigos, respeitando o máximo de 3 por combate; proporção entre grupos pendente. |
| 1.6 | 11/11/2026 | Definido limite de 3 inimigos por combate; registrada a chance de 15% de encontro múltiplo e o limite de 5 inimigos por sala. |
| 1.5 | 11/11/2026 | Definida em 15% a chance de combate com mais de 1 inimigo; máximo de inimigos por sala segue 5; máximo por combate pendente. |
| 1.4 | 11/11/2026 | Definido limite de 5 inimigos por sala e chance de combate com mais de 1 inimigo ao encostar; probabilidade/seleção pendentes. |
| 1.3 | 11/11/2026 | Registrados encontros aleatórios nas salas acionados por contato e a contagem de 1 turno após cada ataque inimigo. |
| 1.2 | 11/11/2026 | Confirmado que a renovação da análise ou da defesa redefine a duração do efeito para 2 turnos. |
| 1.1 | 11/11/2026 | Confirmado que análise e defesa não acumulam, mas podem ser renovadas; regras operacionais de renovação e contagem ainda pendentes. |
| 1.0 | 11/11/2026 | Confirmado que a defesa reduz 50% de todos os ataques inimigos por 2 turnos e que a rodada segue Lunara → todos os inimigos → Lunara. Ordem interna dos inimigos e contagem exata dos efeitos pendentes. |
| 0.9 | 11/11/2026 | Definidos o bônus de análise do Hat (+40% contra o inimigo analisado por 2 turnos) e a defesa (redução de 50% por 2 turnos); contagem/escopo operacional ainda pendentes. |
| 0.8 | 11/11/2026 | Definido que os inimigos agem após a ação de Lunara e que a defesa reduz o dano recebido em 50%; duração/escopo da defesa ainda pendentes. |
| 0.7 | 11/11/2026 | Definido o turno de Lunara com ações de ataque, análise ou defesa; análise aplica-se apenas ao inimigo analisado por 2 turnos. Valor de bônus, defesa e sequência de turnos ainda pendentes. |
| 0.6 | 11/11/2026 | Confirmado que itens ambientais são combinados pelo inventário; ao recusar a dica no fluxo de saída do meta-puzzle, o Hat permanece no puzzle. Estado da pessoa jogadora após a recusa pendente. |
| 0.5 | 11/11/2026 | Registrado que os meta-puzzles acontecem dentro do jogo; interface e formato específico pendentes. |
| 0.4 | 11/11/2026 | Adicionado combate em turnos e habilidade do Hat de analisar fraquezas inimigas consumindo um turno, aumentando o dano de Lunara; duração e valores de balanceamento pendentes. |
| 0.3 | 11/11/2026 | Especificado que, ao tentar sair de um meta-puzzle com `Esc`, o Hat pergunta se a pessoa quer uma dica; resultado após a pergunta permanece pendente. |
| 0.2 | 11/11/2026 | Acrescentadas as decisões parciais de Gameplay: meta-puzzles com opção de saída por Esc e puzzles ambientais com itens espalhados que são combinados para resolvê-los. Restam perguntas do Bloco D. |
| 0.1 | 11/11/2026 | Snapshot parcial do Discovery: visão, público, modelo comercial e direção técnica aceitos; Gameplay e demais blocos ainda em aberto. |

## Sumário

1. [Visão Geral](#1-visão-geral)
2. [Gameplay](#2-gameplay)
3. [Conteúdo do Jogo](#3-conteúdo-do-jogo)
4. [Interface e Experiência (UX/UI)](#4-interface-e-experiência-uxui)
5. [Arte e Direção Visual](#5-arte-e-direção-visual)
6. [Áudio](#6-áudio)
7. [Arquitetura Técnica (React + Phaser)](#7-arquitetura-técnica-react--phaser)
8. [Monetização e Live Ops](#8-monetização-e-live-ops)
9. [Produção e Gestão](#9-produção-e-gestão)
10. [Qualidade, Testes e Lançamento](#10-qualidade-testes-e-lançamento)
11. [Requisitos Consolidados](#11-requisitos-consolidados)
12. [Premissas, Riscos Abertos e Perguntas Pendentes](#12-premissas-riscos-abertos-e-perguntas-pendentes)
13. [Apêndices](#13-apêndices)

---

## 1. Visão Geral

### 1.1 Elevator Pitch

Em um Puzzle-RPG top-down, Lunara é transportada para outro mundo, resolve puzzles e enfrenta inimigos. A demo de 15 min, marcada por curiosidade e melancolia, termina no encontro com o Hat of Eternity. No jogo completo, o chapéu senciente acompanha Lunara, oferece dicas e quebra a quarta parede.

### 1.2 Conceito

A pessoa jogadora controla Lunara, que é subitamente teleportada de sua vida normal para outro mundo. A demo termina quando Lunara encontra o **Hat of Eternity**, após puzzles e encontros com inimigos; antes disso, as habilidades do Hat não estão disponíveis. No jogo completo, o chapéu mágico senciente passa a acompanhar Lunara, ajuda com puzzles, analisa inimigos e sabe que está dentro de um jogo. O conceito combina fantasia de portal, puzzles e elementos de RPG; o foco maior é em puzzles.

### 1.3 Gênero, plataforma e público

| Aspecto | Direção confirmada |
|---|---|
| Gênero | Puzzle-RPG, com maior foco em puzzle. |
| Câmera | Top-down 3/4, conforme imagem de referência de *OneShot*; não isométrica em losangos. |
| Estilo visual | Pixel art 2D; paleta, resolução e dimensões de tiles/sprites **[PENDENTE]**. |
| Público-alvo | 13–20 anos, com foco em fãs de jogos indie narrativos, puzzle e RPG. |
| ClassInd escolhida | 14+. |
| Demo | Gratuita no navegador; Capítulo 1 como prólogo de 15 min, com 1 puzzle e 2 combates, encerrando no encontro com o Hat. Foco em despertar curiosidade, com melancolia. Dicas/Análise do Hat só entram depois da demo. Distribuição prevista via itch.io. |
| Jogo completo | Premium por compra única, com expansões/DLCs pagos planejados; licença pessoal vinculada à plataforma/conta da loja; cada DLC exige o jogo-base na mesma loja/conta. Após o encontro, o Hat acompanha Lunara e suas mecânicas entram em jogo. Distribuição prevista via itch.io e/ou Steam; wrapper desktop Tauri ou Electron ainda não escolhido. EULA pendente. |
| MVP | Sem versão mobile no MVP, conforme direção técnica aceita. |

### 1.4 Pilares

**[PENDENTE]** A lista formal de 3–5 pilares ainda não foi aprovada. Elementos confirmados que podem fundamentá-la são: foco em puzzles; curiosidade e melancolia na demo; e, apenas após o encontro ao final do Capítulo 1, presença diegética do Hat como sistema de dicas, consciência da quarta parede e humor ácido em temas psicológicos/existenciais. O pilar ligado ao Hat pertence ao jogo completo, não é demonstrado como mecânica jogável na demo.

### 1.5 USP

No **jogo completo**, após o encontro que encerra a demo, o **Hat of Eternity** acompanha Lunara, funciona como sistema diegético de dicas para puzzles e quebra a quarta parede, tendo plena consciência de que está dentro de um jogo. Na demo, o encontro apresenta esse diferencial, mas suas mecânicas ainda não são jogáveis.

### 1.6 Referências e diferenciação

- **Referência confirmada:** imagem de *OneShot* anexada pelo usuário para a perspectiva/câmera top-down 3/4; não para uma projeção isométrica em losangos.
- **Estilo aprovado separadamente:** pixel art 2D. A referência não implica adotar personagens, tiles, paleta, interface, narrativa ou mecânicas específicas de *OneShot*; os assets do projeto terão identidade e licenças próprias.
- **[PENDENTE]** Outras referências e a diferenciação comparativa serão definidas no Discovery.

### 1.7 Experiência-alvo

A demo, em formato de prólogo, tem duração-alvo de **15 min** e busca **despertar curiosidade**, com **melancolia** na atmosfera, antes do encontro final com o Hat. Inclui 1 puzzle e 2 combates. **[PENDENTE]** Se o tempo representa primeira jogada, mediana ou outra medida; ritmo detalhado e como medir a resposta emocional. Cadência de dicas do Hat aplica-se apenas ao jogo completo.

### 1.8 ClassInd e justificativa

- **ClassInd indicada:** 14+.
- **Justificativa registrada na entrevista:** combinação de humor ácido do Hat of Eternity com temas psicológicos e existenciais.
- **[PENDENTE]** A validação final da classificação dependerá do conteúdo completo, incluindo cenas, diálogos, temas e representação de violência ou outros conteúdos, caso existam.

### 1.9 Escopo MoSCoW

O modelo comercial e a divisão entre demo e jogo completo estão confirmados. A demo será um prólogo de duração-alvo de 15 min, com 1 puzzle e 2 combates até Lunara encontrar o Hat; seu objetivo é despertar curiosidade. Será produzida por uma pessoa em tempo integral, sem prazo fixado. Dicas, Análise e meta-puzzles vinculados ao Hat ficam fora da demo e entram no jogo completo. Ainda faltam o tipo do puzzle, os inimigos e a regra que limita os combates a 2. A priorização formal MoSCoW de funcionalidades será feita na Fase 5.

| Item de escopo confirmado | Situação |
|---|---|
| Demo gratuita para navegador: prólogo de 15 min, 1 puzzle e 2 combates | Encerra no encontro com o Hat e desperta curiosidade; tipo de puzzle e inimigos **[PENDENTE]**. |
| Jogo completo Premium | Introduz dicas, Análise e fluxo de meta-puzzles vinculados ao Hat após o encontro. |
| Mecânicas jogáveis do Hat na demo | Fora da demo; entram no jogo completo. |
| Versão mobile no MVP | Fora do MVP, conforme recomendação técnica aceita. |
| Priorização Must/Should/Could/Won’t de funcionalidades e conteúdo | **[PENDENTE]** Fase 5 — backlog. |

## 2. Gameplay

### 2.1 Core Loop

A sequência completa micro, macro e meta do core loop ainda está **[PENDENTE]**. A demo do Capítulo 1 é um prólogo de duração-alvo de 15 min com 1 puzzle, 2 combates e encontro com o Hat no encerramento; o foco é despertar curiosidade. A sequência exata e a distribuição desse tempo ainda não foram definidas. O Hat não fornece dicas nem analisa inimigos durante a demo. As mecânicas relacionadas a ele descritas adiante pertencem ao **jogo completo**. Tipos de puzzle já confirmados para o projeto: puzzles ambientais com itens espalhados pelo cenário e combinados pelo inventário; e meta-puzzles que acontecem dentro do jogo, em que `Esc` abre um menu com `Ver dica` e `Sair`. A dica do Hat só é exibida ao escolher `Ver dica`; `Sair` fecha o puzzle. Ao recusar a dica sem escolher `Sair`, Lunara e o Hat permanecem no puzzle. Ao retornar após sair de um meta-puzzle não concluído, o Hat pergunta se Lunara quer continuar de onde parou ou reiniciar; o estado parcial é mantido até esse retorno. **[PENDENTE]** Entrada para fechar o menu sem ver a dica, estado após exibi-la, destino ao sair, persistência entre sessões e alcance do reinício no inventário. Inimigos surgem aleatoriamente pelas salas, com limite de 5 por sala; o contato inicia combate, com 15% de chance de enfrentar mais de 1 inimigo. Esses encontros múltiplos podem conter 2 ou 3 inimigos, respeitando o máximo de 3 por combate. O combate será em turnos: no projeto completo, as opções confirmadas são atacar, pedir ao Hat para analisar um inimigo ou defender-se; a Análise não está disponível na demo, e o conjunto exato das demais ações da demo ainda está **[PENDENTE]**. A análise custa 1 turno e dá a Lunara +40% de dano contra o inimigo analisado por 2 turnos; a defesa reduz em 50% todos os ataques inimigos por 2 turnos. A rodada segue: ação de Lunara → ações de todos os inimigos → turno de Lunara; conta-se 1 turno somente após o ataque de todos os inimigos. Os efeitos não acumulam e, ao renovar, sua duração volta a 2 turnos. A Defesa protege a fase inimiga imediata e a seguinte; a Análise começa no próximo turno de Lunara e vale por 2 turnos ativos. Lunara vence ao derrotar todos os inimigos; quando seu HP chega a 0, perde e retorna ao último checkpoint. O HP máximo e o estado carregado pelo checkpoint estão **[PENDENTE]**. A proporção entre encontros de 2 e de 3 inimigos, a ordem interna dos inimigos, as regras de surgimento, o formato visual dos meta-puzzles e o estado da interface após exibir a dica ainda serão definidos; o diagrama Mermaid será elaborado após essa definição.

### 2.2 Mecânicas

Os IDs abaixo são provisórios para rastreabilidade; os detalhes de implementação e critérios de aceite dependem das respostas de Gameplay. **Escopo confirmado:** `MEC-002`, `MEC-003`, `MEC-004` e `MEC-006` (dependentes do Hat) só entram no jogo completo. O Hat é encontrado no final da demo, que contém 1 puzzle e 2 combates; o tipo do puzzle e as regras dos encontros continuam pendentes.

| ID | Mecânica | Entrada | Regras conhecidas / pendentes | Feedback | Critério de aceite |
|---|---|---|---|---|---|
| MEC-001 | Puzzle ambiental com itens | Inventário; controles de coleta e seleção **[PENDENTE]** | Confirmado: itens espalhados pelo cenário são combinados pelo inventário para resolver puzzles ambientais. Lista de itens, receitas/regras de combinação e tratamento de combinações incorretas **[PENDENTE]**. | **[PENDENTE]** | **[PENDENTE]** |
| MEC-002 | Dicas diegéticas do Hat of Eternity | `Esc` abre o menu; a pessoa pode escolher `Ver dica`. | **Somente no jogo completo.** Confirmado: o texto da dica só aparece após escolher `Ver dica`; recusar sem escolher `Sair` mantém Lunara e o Hat no puzzle. Entrada de recusa, níveis e conteúdo das dicas, estado após visualizá-las e consequências de uso frequente **[PENDENTE]**. | Menu com `Ver dica` e `Sair`; texto da dica oculto até a escolha. | Dado um meta-puzzle aberto, quando a pessoa pressiona `Esc`, então vê `Ver dica` e `Sair` sem ver o texto da dica; quando escolhe `Ver dica`, então o texto da dica é exibido. |
| MEC-003 | Menu do meta-puzzle, saída e retorno | `Esc` abre menu com `Ver dica` e `Sair`; ao retornar após sair, o Hat oferece `Continuar` ou `Reiniciar`. Navegação nas opções **[PENDENTE]**. | **Somente no jogo completo.** `Sair` fecha o meta-puzzle; o estado parcial é mantido para um retorno. Ao reabrir um puzzle incompleto, `Continuar` retoma de onde parou e `Reiniciar` recomeça o puzzle. Recusar a dica sem sair mantém Lunara e o Hat no puzzle. Destino ao sair, persistência entre sessões, inventário ao reiniciar e entrada para fechar o menu **[PENDENTE]**. | Menu contextual e pergunta do Hat ao retorno; feedback de transição **[PENDENTE]**. | Dado um meta-puzzle incompleto e um estado parcial, quando a pessoa escolhe `Sair` e depois retorna, então o Hat oferece continuar ou reiniciar; ao continuar, recupera o estado parcial; ao reiniciar, recomeça o puzzle. |
| MEC-004 | Consciência da quarta parede do Hat | **[PENDENTE]** | **Somente no jogo completo como mecânica jogável.** Confirmado que o Hat sabe estar dentro de um jogo e quebra a quarta parede. Como essa característica se manifesta dentro do jogo e sua relação com menus, configurações, arquivos ou memórias **[PENDENTE]**. | **[PENDENTE]** | **[PENDENTE]** |
| MEC-005 | Combate em turnos | Selecionar a ação de Lunara; no jogo completo há ataque, Análise do Hat ou Defesa. Na demo, Análise está fora do escopo; mapeamento das demais ações **[PENDENTE]**. | A rodada segue Lunara → todos os inimigos → Lunara; conta-se 1 turno somente após a fase inimiga. Ao derrotar todos os inimigos, Lunara vence; quando seu HP chega a 0, perde e retorna ao último checkpoint. Ordem interna dos inimigos, HP máximo e conteúdo do checkpoint **[PENDENTE]**. | **[PENDENTE]** | Dado um combate ativo, quando todos os inimigos são derrotados, então Lunara vence; quando o HP de Lunara chega a 0, então perde e retorna ao último checkpoint. |
| MEC-006 | Análise de fraquezas pelo Hat | Opção de análise no turno de Lunara; entrada específica **[PENDENTE]** | **Somente no jogo completo.** A análise custa 1 turno e aumenta em 40% o dano apenas contra o inimigo analisado por 2 turnos. O efeito não acumula; pode ser renovado e a duração retorna a 2 turnos. O efeito começa no próximo turno de Lunara, com 2 turnos ativos; após a fase de ataques de todos os inimigos em cada turno ativo, desconta-se 1. Expira ao fim do segundo turno ativo. **[PENDENTE]** Exceções sem ataque inimigo e início da renovação. | **[PENDENTE]** | **[PENDENTE]** |
| MEC-007 | Defesa de Lunara | Opção de defesa no turno de Lunara; entrada específica **[PENDENTE]** | A defesa reduz em 50% todos os ataques inimigos por 2 turnos. O efeito não acumula; pode ser renovado e a duração retorna a 2 turnos. Protege a fase de ataques inimigos imediatamente após a escolha e a seguinte; ao final de cada uma, desconta-se 1 dos 2 turnos. Expira ao fim da segunda fase protegida. **[PENDENTE]** Exceções sem ataque inimigo. | **[PENDENTE]** | **[PENDENTE]** |
| MEC-008 | Encontros aleatórios por contato | Inimigos surgem aleatoriamente nas salas; contato com Lunara | Confirmado: há no máximo 5 inimigos por sala; ao encostar em um deles, começa o combate por turnos. Há 15% de chance de o encontro incluir mais de 1 inimigo; encontros múltiplos podem conter 2 ou 3 inimigos (máximo 3 por combate). Proporção entre grupos de 2 e 3, regras de surgimento e reaparecimento **[PENDENTE]**. | **[PENDENTE]** | **[PENDENTE]** |

### 2.3 Controles e mapeamento

- **Dispositivos aceitos como alvo:** teclado, mouse e gamepad.
- **Escopo:** os controles do menu de meta-puzzle e da Análise do Hat abaixo aplicam-se ao jogo completo, não à demo; o uso de `Esc` fora desses contextos ainda está **[PENDENTE]**.

| Contexto | Entrada | Ação | Estado |
|---|---|---|---|
| Meta-puzzle | `Esc` | Abrir menu com `Ver dica` e `Sair`. | A dica não é exibida automaticamente. |
| Menu do meta-puzzle | `Ver dica` (navegação **[PENDENTE]**) | Exibir o texto da dica do Hat. | Estado após a exibição **[PENDENTE]**. |
| Menu do meta-puzzle | `Sair` (navegação **[PENDENTE]**) | Fechar o meta-puzzle e manter seu estado parcial para um possível retorno. | Destino e persistência entre sessões **[PENDENTE]**. |
| Retorno a um meta-puzzle incompleto | `Continuar` / `Reiniciar` (navegação **[PENDENTE]**) | Escolher entre retomar de onde parou ou recomeçar o puzzle após a pergunta do Hat. | Efeito do reinício sobre o inventário **[PENDENTE]**. |
| Menu do meta-puzzle | Recusar dica sem sair (entrada **[PENDENTE]**) | Continuar no puzzle sem ver a dica. | Lunara e o Hat permanecem no puzzle. |
| Puzzle ambiental | Inventário; controles de coleta/seleção **[PENDENTE]** | Combinar pelo inventário os itens encontrados no cenário. | A combinação via inventário está confirmada; controles específicos e interface ainda estão **[PENDENTE]**. |
| Combate — turno de Lunara | Seleção de ação; mapeamento **[PENDENTE]** | No jogo completo, escolher entre atacar, solicitar Análise do Hat ou defender-se; na demo, Análise não aparece. Depois, os inimigos agem e o turno retorna a Lunara. | Ciclo de turnos confirmado; ações restantes da demo, interface, mapeamento e ordem interna dos inimigos pendentes. |

O restante do mapeamento de gameplay, menus, remapeamento e comportamento por dispositivo está **[PENDENTE]**.

### 2.4 Câmera

Câmera top-down 3/4 em pixel art, conforme referência visual anexada de *OneShot*; não usar projeção isométrica em losangos. Resolução de mundo, escala, enquadramento, limites e comportamento em transições são **[PENDENTE]**.

### 2.5 Física e colisões

Contato de Lunara com um inimigo inicia o combate por turnos. **[PENDENTE]** Velocidade, geometria dos colisores, distância/condição exata de contato, bloqueios, física e demais regras de colisão.

### 2.6 Vitória, derrota, continue e respawn

**Vitória confirmada:** Lunara vence o combate ao derrotar todos os inimigos. **Derrota confirmada:** quando o HP de Lunara chega a 0, Lunara perde e retorna ao último checkpoint. Isso não confirma, por si só, uma tela de Game Over ou a morte da personagem.

**[PENDENTE]** HP máximo e dano inicial; quando e onde o checkpoint é ativado; posição, HP/recursos, inimigos, itens, puzzles e escolhas restaurados após a derrota; presença de tela de Game Over, múltiplos finais e outras consequências.

### 2.7 Progressão

Há pelo menos um checkpoint ao qual Lunara retorna após perder um combate. **[PENDENTE]** Regras e localização dos checkpoints, estrutura linear ou com hubs, regiões, capítulos após o Capítulo 1, desbloqueios e progressão de personagem.

### 2.8 Economia

**[PENDENTE]** Moeda, recursos consumíveis, loja, colecionáveis e economia interna. O modelo Premium da distribuição não define, por si só, a existência de economia dentro do jogo.

### 2.9 Dificuldade, curva e onboarding

**[PENDENTE]** Curva de dificuldade, acessibilidade dos puzzles, tutorial e onboarding de 60–90 segundos.

### 2.10 Sistemas de suporte

**No jogo completo, após o encontro que encerra a demo**, o Hat oferece suporte em puzzles e combate: em um meta-puzzle, `Esc` abre um menu com `Ver dica` e `Sair`; só `Ver dica` revela o texto, enquanto `Sair` fecha o puzzle. Se a pessoa recusa a dica sem sair, Lunara e o Hat permanecem no puzzle. Ao reabrir um meta-puzzle incompleto após sair, o Hat oferece continuar de onde parou ou reiniciar; o estado parcial é mantido até essa escolha.

**Encontros presentes também na demo:** inimigos surgem aleatoriamente nas salas (máximo 5 por sala); o contato inicia combate, com 15% de chance de o encontro incluir mais de 1 inimigo. Encontros múltiplos podem ter 2 ou 3 inimigos, com limite de 3 por combate. No jogo completo, o turno de Lunara pode ser usado para atacar, pedir ao Hat que analise um inimigo ou defender-se; na demo, pedir Análise não é uma opção e as ações restantes ainda precisam de confirmação detalhada; após a ação dela, todos os inimigos agem e o turno retorna a Lunara, contando-se 1 turno somente após o ataque de todos os inimigos. A análise custa 1 turno e aumenta em 40% o dano apenas contra o inimigo analisado por 2 turnos; a defesa reduz em 50% todos os ataques inimigos por 2 turnos. Esses efeitos não acumulam, mas podem ser renovados, redefinindo a duração para 2 turnos. A Defesa protege a fase inimiga imediata e a seguinte; a Análise começa no próximo turno de Lunara e vale por 2 turnos ativos. A proporção entre grupos de 2 e 3 inimigos, a ordem interna dos inimigos, as regras de surgimento, o ponto exato de ativação/expiração dos efeitos renovados e o estado da interface após visualizar a dica ainda estão **[PENDENTE]** (MEC-002/MEC-003/MEC-005/MEC-006/MEC-007/MEC-008). Outros sistemas de suporte, como registro de objetivos, diário, mapa, opções de acessibilidade e ajuda contextual, ainda não foram definidos.

### 2.11 Balanceamento

Parâmetros confirmados para o jogo completo: a Análise do Hat aumenta o dano em 40% contra o inimigo analisado por 2 turnos; a Defesa de Lunara reduz em 50% todos os ataques inimigos por 2 turnos. A Análise não está disponível na demo; a disponibilidade da Defesa na demo ainda está **[PENDENTE]**. Os efeitos não acumulam e, ao serem renovados, a duração retorna a 2 turnos; conta-se um turno somente após o ataque de todos os inimigos. A Defesa cobre a fase inimiga imediata e a seguinte; a Análise começa no próximo turno de Lunara e dura 2 turnos ativos. Lunara perde quando seu HP chega a 0. **[PENDENTE]** HP máximo, dano e recuperação no checkpoint, exceções sem ataques inimigos, renovação de Análise já ativa e demais valores de balanceamento. Para evitar números inventados, a tabela final `Parâmetro | Padrão | Mín | Máx | Unidade | Obs` será preenchida após definição das mecânicas, dificuldade e ritmo.

| Momento após a escolha em T | Análise escolhida em T | Defesa escolhida em T |
|---|---|---|
| Fase inimiga de T | Bônus ainda inativo; os 2 turnos ativos não começaram. | Redução de 50% contra os ataques de todos os inimigos; ao fim da fase, resta 1 turno protegido. |
| Turno de Lunara e fase inimiga de T+1 | Bônus de 40% contra o alvo está ativo; ao fim da fase inimiga, resta 1 turno ativo. | Redução de 50% contra os ataques de todos os inimigos; ao fim da fase, a Defesa expira. |
| Turno de Lunara e fase inimiga de T+2 | Bônus de 40% contra o alvo está ativo; ao fim da fase inimiga, a Análise expira. | Defesa inativa. |

## 3. Conteúdo do Jogo

### 3.1 Personagens jogáveis

| ID provisório | Personagem | Informação confirmada | Informação pendente |
|---|---|---|---|
| ENT-001 | Lunara | Protagonista controlada pela pessoa jogadora; garota que vivia uma vida normal antes de ser teleportada para outro mundo. Encontra o Hat ao final da demo. Possui HP; ao chegar a 0 em combate, perde e retorna ao último checkpoint. | Idade, aparência, HP máximo, demais atributos, habilidades, voz, recuperação no checkpoint e arco completo. |

### 3.2 Inimigos, NPCs e chefes

- **ENT-002 — Hat of Eternity:** chapéu mágico senciente encontrado por Lunara no encerramento da demo. A partir do jogo completo, acompanha Lunara, oferece dicas de puzzles, pode analisar fraquezas de inimigos durante o combate e tem consciência de estar dentro de um jogo. Essas habilidades não são jogáveis na demo.
- Inimigos surgem aleatoriamente pelas salas, com limite de 5 por sala; o contato com Lunara inicia o combate por turnos. Há 15% de chance de encontro múltiplo, que pode incluir 2 ou 3 inimigos (máximo 3 por combate).
- **[PENDENTE]** Elenco e IDs `ENT-###` de inimigos, tipos, atributos, comportamento/FSM, ordem de ação, proporção dos encontros de 2 versus 3 inimigos, chefes e outros NPCs; regras detalhadas de surgimento.

### 3.3 Itens e coletáveis

Está confirmado que puzzles ambientais terão itens espalhados pelo cenário, combinados pelo inventário para resolver os puzzles. **[PENDENTE]** Lista e IDs `ITM-###`, regras de coleta, receitas/regras específicas de combinação, tratamento de combinações incorretas, itens-chave, consumíveis e colecionáveis.

### 3.4 Níveis e fases

- A demo gratuita deverá incluir o **Capítulo 1 jogável** como prólogo de **15 min**, com **1 puzzle e 2 combates** antes do encontro com o Hat, que encerra o capítulo. O objetivo é despertar curiosidade; a produção é individual, sem data fixa de lançamento.
- As mecânicas de dicas, Análise de inimigos e meta-puzzles vinculados ao Hat começam apenas no jogo completo; o encontro na demo é narrativo.
- **[PENDENTE]** Tipo e solução do puzzle, tipos de inimigos, como garantir 2 combates diante do surgimento aleatório, quantidade e nomes de níveis (`LVL-##`), mapas, cenas, checkpoints e conteúdo posterior ao Capítulo 1.

### 3.5 Level design, teaching moments e Tiled

- **Ferramenta/formato de mapa aceito como direção técnica:** Tiled, arquivos `.tmj`.
- Puzzles ambientais usarão itens espalhados pelo cenário, combinados via inventário para resolver o puzzle.
- Inimigos surgem aleatoriamente pelas salas, até 5 por sala; o contato inicia o combate. Há 15% de chance de enfrentar mais de 1 inimigo; esses encontros podem ter 2 ou 3 inimigos, com máximo de 3 por combate.
- **[RISCO]** O surgimento aleatório pode gerar mais de 2 combates ou alongar a demo além de 15 min. **[PENDENTE]** Definir como limitar o número de combates na demo sem alterar silenciosamente o máximo de 5 inimigos por sala e a chance de 15% de encontro múltiplo; aferir o ritmo em playtests.
- **[PENDENTE]** Proporção de encontros com 2 versus 3 inimigos, algoritmo de posicionamento e frequência/reaparecimento; distribuição/legibilidade dos itens, estrutura de salas, navegação, teaching moments, checkpoints e critérios de conclusão.

### 3.6 Narrativa, personagens e diálogos

**Premissa confirmada:** Lunara vivia uma vida normal até ser teleportada repentinamente para outro mundo. O Capítulo 1 da demo é um prólogo de cerca de 15 min com 1 puzzle e 2 combates; tem foco em despertar curiosidade, mantendo a melancolia como emoção-alvo, e termina quando Lunara encontra o Hat of Eternity. No jogo completo, o Hat acompanha Lunara; o tom combina humor ácido do Hat com temas psicológicos e existenciais, e o Hat sabe estar dentro de um jogo. As mecânicas ligadas a essa consciência não são jogáveis na demo.

**[PENDENTE]** Sinopse e cenas do Capítulo 1 até o encontro, estrutura dos capítulos seguintes, conflitos, elenco adicional, escolhas, diálogos, finais, cronologia e limites da quebra da quarta parede.

## 4. Interface e Experiência (UX/UI)

### 4.1 Fluxo de telas

**Demo confirmada:** puzzles e encontros com inimigos → encontro com o Hat → fim do Capítulo 1. A sequência exata entre puzzles e combates ainda está **[PENDENTE]**. Não há gameplay de dicas, Análise ou menu de meta-puzzle do Hat antes do encontro.

**Fluxo local do jogo completo:** meta-puzzle → `Esc` → menu com `Ver dica` e `Sair`; `Ver dica` revela o texto da dica do Hat; `Sair` fecha o puzzle e mantém o estado parcial. No retorno ao meta-puzzle incompleto, o Hat pergunta se Lunara deseja `Continuar` de onde parou ou `Reiniciar`. Recusar a dica sem sair mantém Lunara e o Hat no puzzle. **[PENDENTE]** Entrada para fechar o menu sem escolher uma opção, estado após visualizar a dica, tela de retorno ao sair, persistência entre sessões e alcance do reinício.

**Fluxo de combate confirmado:** combate → derrotar todos os inimigos → vitória; HP de Lunara chega a 0 → derrota → último checkpoint. **[PENDENTE]** Tela ou transição intermediária na derrota.

**[PENDENTE]** Fluxo geral de telas e estados ainda não especificado. O template do GDD exige avaliar Boot, Preload, Menu, Jogo, Pausa, Game Over e Créditos; a presença e as regras de cada tela — especialmente Game Over — não estão confirmadas neste ponto.

### 4.2 Wireframes textuais

O inventário é necessário para combinar itens de puzzles ambientais. **No jogo completo**, o menu contextual do meta-puzzle contém as opções `Ver dica` e `Sair`; o conteúdo da dica fica oculto até a escolha de `Ver dica`. Ao reabrir um puzzle incompleto, uma pergunta do Hat apresenta `Continuar` e `Reiniciar`. **[PENDENTE]** Layout, navegação e feedback do inventário, do menu contextual e dessa pergunta; wireframes de menu principal, HUD, diálogo, pausa, configurações e demais telas.

### 4.3 HUD

O HP de Lunara é uma regra de combate confirmada; a forma de apresentá-lo no HUD ainda está **[PENDENTE]**. Também estão pendentes os demais elementos de HUD, estados contextuais, legibilidade e comportamento em gameplay.

### 4.4 Menus e configurações

**[PENDENTE]** Estrutura dos menus, configurações, acessibilidade, idioma, áudio e remapeamento. A relação dessas telas com a meta-narrativa do Hat também não foi definida.

### 4.5 Juice

**[PENDENTE]** Transições, animações de interface, partículas, vibração, feedback de interação e efeitos de resposta a puzzles.

### 4.6 Acessibilidade

O template do GDD requer tratar WCAG 2.2, contraste mínimo de 4.5:1, remapeamento, opções para daltonismo, reduced motion, legendas e fotossensibilidade (incluindo avaliação de estímulos acima de 3 flashes/s). Esses pontos ainda precisam virar especificações, critérios verificáveis e testes para o jogo.

### 4.7 Internacionalização

O GDD final deve prever expansão de texto de pelo menos 30% e documentar i18n. **[PENDENTE]** Idiomas de lançamento, fontes, regras de layout, localização de imagens e processo de tradução.

## 5. Arte e Direção Visual

### 5.1 Estilo e moodboard

- **Estilo confirmado:** pixel art 2D com perspectiva top-down 3/4, não isométrica em losangos.
- **Referência fornecida:** imagem de *OneShot* para leitura de perspectiva e profundidade do cenário. Não copiar nem distribuir seus sprites, tiles, personagens ou interface como assets do projeto.
- **[PENDENTE]** Identidade visual própria, paleta, nível de detalhe, proporções, referências adicionais e composição do moodboard.

### 5.2 Paleta e tipografia

**[PENDENTE]** Cores em HEX, tipografias, licenças, hierarquia visual e fontes alternativas. As cores da captura de *OneShot* não foram aprovadas como paleta de *Chronics of Lunara*.

### 5.3 Especificações visuais

Pixel art 2D está confirmada. **[PENDENTE]** Resolução-base/nativa, tamanho de tiles e sprites, escala de exibição, FPS de animação, formatos finais, atlas e compressão. Escala inteira e filtragem apropriada para pixel art devem ser avaliadas na Fase 3.

### 5.4 Tabela de assets visuais

**Política de origem decidida:** assets do projeto serão criados pelo responsável ou com assistência de IA. Nenhum asset visual específico foi selecionado ou aprovado ainda. Ao produzir cada item `AST-###`, registrar autoria, ferramenta/modelo e versão quando aplicável, termos para uso comercial, prompts/insumos relevantes e comprovação de que as entradas podem ser usadas. Não presumir que toda saída de IA tenha automaticamente os mesmos direitos de um asset desenhado manualmente.

### 5.5 Animações e VFX

**[PENDENTE]** Lista de animações de personagem, efeitos de ambiente, VFX de puzzle, estados e limites de flashes/movimento.

### 5.6 Convenções de nomes

Convenções exigidas para o GDD final: `snake_case` e prefixos `spr_`, `bgm_`, `sfx_`, `ui_` e `tm_`. A aplicação a arquivos e pastas será documentada no pipeline de produção.

## 6. Áudio

### 6.1 Direção sonora

**[PENDENTE]** Identidade sonora, música dinâmica ou estática, uso de silêncio, vozes e relação entre som e quebra da quarta parede.

### 6.2 SFX e BGM

Nenhuma faixa ou efeito foi selecionado. A política é criar áudio pelo responsável ou com assistência de IA; para cada faixa/efeito, registrar IDs `SFX-###`/`BGM-##`, ferramenta/termos comerciais quando houver IA, direitos dos insumos e formatos OGG/MP3/M4A, conforme o template.

### 6.3 Mixagem e reprodução

**[PENDENTE]** Níveis, ducking, mixagem, opções de áudio e desbloqueio do `AudioContext` nos navegadores.

### 6.4 Licenças

Os assets serão produzidos pelo responsável ou com assistência de IA. **[PENDENTE]** Ferramentas/serviços a utilizar, termos comerciais aplicáveis a cada saída, direitos de insumos, créditos e processo de atribuição; registrar evidências para cada material antes da distribuição.

## 7. Arquitetura Técnica (React + Phaser)

### 7.1 React Shell, EventBus e Phaser

Diagrama conceitual exigido pelo modelo; o contrato e o fluxo de eventos serão detalhados na Fase 3.

```mermaid
flowchart LR
  R["React Shell — UI e estado da aplicação"]
  E["EventBus tipado — contrato a definir"]
  P["Phaser — runtime e cenas do jogo"]
  R <-->|"mensagens pelo contrato"| E
  E <-->|"mensagens pelo contrato"| P
```

**Regra de separação já estabelecida:** React não manipula GameObjects do Phaser diretamente; Phaser não importa componentes React. A comunicação passa pelo contrato definido para o EventBus.

### 7.2 Stack e versões

| Componente | Direção aceita |
|---|---|
| React | 18+ |
| Phaser | 3.80+ |
| Linguagem | TypeScript em modo strict |
| Build/dev server | Vite |
| Estado da UI | Zustand |
| Estilos de UI | Tailwind |
| Mapas | Tiled, formato `.tmj` |
| Wrapper desktop | Tauri ou Electron; escolha final pendente de ADR. |

As versões mínimas foram aceitas como direção, não como lockfile final.

### 7.3 Estrutura de pastas

Estrutura-alvo requerida pelo template, a consolidar na Fase 3:

```text
src/
├── game/
├── core/
├── ui/
├── store/
├── services/
├── assets/
└── types/
```

### 7.4 Cenas Phaser

**[PENDENTE]** Cenas, transições, ciclo de vida, pré-carregamento e divisão entre cenas de menu, jogo e interface.

### 7.5 Contrato do EventBus e ciclo de vida

Requisitos técnicos registrados para a arquitetura final: EventBus tipado; controle de volume de eventos por throttle/batch quando necessário; limpeza de listeners em `SHUTDOWN`; compatibilidade com React `StrictMode` e destruição do jogo com `destroy(true)`. Nomes, payloads `EVT-###`, políticas de erro e contrato de lifecycle serão detalhados nos ADRs.

### 7.6 Estado React, Phaser, registry e storage

**Regra confirmada:** responsabilidades devem ser separadas; React não acessa GameObjects, e lógica determinística pura vive em `src/core/`. **[PENDENTE]** Esquema preciso de estado React/Zustand, estado runtime Phaser, registry e persistência.

### 7.7 Padrões de arquitetura

ECS leve, pooling, FSM, delta-time e arquitetura data-driven deverão ser avaliados e documentados por sistema. **[PENDENTE]** A decisão de adoção, escopo e justificativa será feita na Fase 3/4; este snapshot não assume que todos serão usados.

### 7.8 Pipeline de assets

- Tiled `.tmj`: direção técnica aceita.
- Pixel art 2D foi confirmada pelo usuário, independentemente da referência de câmera. Na Fase 3, avaliar `pixelArt: true`, `roundPixels: true` e escala inteira no Phaser, além de documentar atlases e lazy-loading.
- **[PENDENTE]** Limite de textura/atlas, formatos, pacotes de carregamento e validação de renderização em diferentes resoluções.

### 7.9 Save e migração

- **Direção aceita:** save local/offline com meta-persistência ligada à quarta parede.
- **Gameplay do jogo completo confirmado:** o estado parcial de um meta-puzzle incompleto deve estar disponível quando a pessoa sai e retorna para escolher entre continuar ou reiniciar. Esse fluxo não pertence à demo e não confirma, por si só, persistência após fechar/recarregar o jogo; esse escopo permanece **[PENDENTE]**.
- **Checkpoint confirmado:** quando Lunara perde um combate, volta ao último checkpoint. Quais dados são restaurados e se o checkpoint persiste entre sessões estão **[PENDENTE]**.
- **Tecnologias consideradas no direcionamento:** `IndexedDB`/filesystem; a estratégia concreta por plataforma será fixada em ADR.
- **[PENDENTE]** Dados que persistem, momento de gravação, semântica da meta-persistência, sincronização entre plataformas e política de recuperação.
- O GDD final deverá documentar save versionado, migração e o formato-modelo `{version, updatedAt, profile, progress, settings, checksum?}`; campos efetivos e uso de checksum ainda não estão definidos.

### 7.10 Escala e visibilidade

O template requer documentar Scale Manager `FIT` + `CENTER_BOTH`, DPR e comportamento em `visibilitychange`. Com pixel art confirmada, a Fase 3 deverá validar escala inteira e pixels nítidos sem distorção. **[PENDENTE]** Resolução lógica, valores de escala e tratamento por navegador/wrapper.

### 7.11 Orçamento de performance

Alvos quantitativos exigidos pelo template para planejar e validar: TTI <3 s em desktop; bundle gzip <500 KB sem Phaser; draw calls <100; memória <256 MB. O alvo de FPS precisa ser definido com unidade e condições de teste. Esses limites ainda precisam ser validados no hardware/navegadores de referência.

### 7.12 Backend

**[PENDENTE]** Necessidade de backend, contas, sincronização, distribuição de conteúdo e dependências de serviços externos. Save local/offline está confirmado como direção, mas isso não determina sozinho se haverá backend para outros recursos.

### 7.13 Telemetria

**[PENDENTE]** Eventos, consentimento, dados coletados, retenção, opt-out e política de privacidade.

### 7.14 Testes

O template prevê Vitest, Testing Library, Playwright, modo `?debug=1` e playtests. **[PENDENTE]** Pirâmide de testes, cenários, navegadores/plataformas-alvo e integração ao CI.

### 7.15 Build, CI e deploy

O template requer documentar Vite, `manualChunks`, CI e deploy. **[PENDENTE]** Política de chunks, hospedagem da demo, publicação desktop e pipeline de releases.

### 7.16 Segurança e privacidade

O GDD final deverá tratar CSP, LGPD, GDPR e COPPA. **[PENDENTE]** Dados pessoais eventualmente tratados, base legal, consentimento, retenção, controles de segurança e aplicabilidade jurídica ao público e às plataformas.

### 7.17 ADRs

**[PENDENTE]** ADRs React + Phaser ainda não foram redigidos. Serão conduzidos na Fase 3, antes da redação final da arquitetura no GDD.

## 8. Monetização e Live Ops

### 8.1 Modelo comercial

Modelo comercial confirmado: demo web gratuita do Capítulo 1 + jogo completo Premium vendido por compra única; expansões/DLCs pagos integram a estratégia do produto. A experiência não terá anúncios nem dark patterns. Licença de uso para compradores e condições jurídicas de cada DLC ainda serão redigidas.

### 8.2 Ofertas e preços

- Demo: gratuita.
- Jogo completo: Premium por compra única.
- Expansões/DLCs: conteúdo pago previsto; cada DLC exige o jogo-base na mesma plataforma/conta da loja.
- **[PENDENTE]** Venda avulsa versus bundles, preço, moeda, descontos, conteúdo de cada DLC/edição, termos de acesso e redação da EULA.

### 8.3 Anúncios

**Não aplicável — anúncios foram excluídos do modelo comercial confirmado.**

### 8.4 Pós-lançamento

**[PENDENTE]** Atualizações, DLC, suporte, política de compatibilidade, calendário e eventual conteúdo pós-lançamento.

## 9. Produção e Gestão

### 9.1 RACI

**Equipe confirmada:** uma pessoa com dedicação integral à demo; nenhuma quantidade exata de horas por semana foi informada. **[PENDENTE]** Papéis acumulados por essa pessoa, eventuais serviços externos, responsáveis/aprovadores/consultados e disponibilidade para playtests.

### 9.2 Milestones

O roadmap final deverá cobrir Protótipo → Vertical Slice → Alpha → Beta → Release. Como a demo não tem prazo fixado, os marcos serão planejados em ordem e com critérios de saída, sem inventar datas de lançamento. O Capítulo 1 tem alvo de 15 min, 1 puzzle, 2 combates e encontro final com o Hat; implementar dicas, Análise e menu de meta-puzzles do Hat não é requisito de saída da demo. Tipo do puzzle, regras dos dois combates, estimativas relativas, responsáveis por papel e critérios de entrada/saída ainda serão definidos.

### 9.3 Backlog MoSCoW

**Corte confirmado:** o backlog da demo não incluirá implementação jogável de dicas, Análise ou meta-puzzles vinculados ao Hat; essas tarefas pertencem ao jogo completo. **[PENDENTE]** Backlog `BKL-###`, Must/Should/Could/Won’t, dependências, DoD e prioridades serão construídos na Fase 5, após o Game Brief aprovado.

### 9.4 Gantt

**Prazo da demo: indeterminado.** O Gantt final poderá usar semanas relativas a partir do início da produção, sem datas absolutas de release. **[PENDENTE]** Durações, dependências, capacidade semanal quantificada e buffer de 30% previstos no modelo, a estimar após definir o MVP.

### 9.5 DoR e DoD

**[PENDENTE]** Critérios de Definition of Ready e Definition of Done por tipo de tarefa.

### 9.6 Riscos

**[RISCO]** Equipe de uma pessoa e prazo aberto podem ampliar o escopo da demo sem um critério claro de conclusão. **[DECIDIDO]** O conteúdo obrigatório do prólogo foi reduzido a 1 puzzle e 2 combates, culminando no encontro com o Hat. **[SUPOSIÇÃO] Mitigação adicional:** definir critérios de saída por milestone para validação no Game Brief. **[RISCO]** Encontros aleatórios podem produzir mais de 2 combates e ampliar a duração além de 15 min; a regra de limite e métricas de playtest serão definidas no planejamento. **[DECIDIDO]** A demo é um prólogo para despertar curiosidade, não uma validação das mecânicas jogáveis do Hat; esse é um recorte de produto consciente. **[RISCO] Residual:** o interesse em continuar precisa ser avaliado com público-alvo; testes das mecânicas do Hat ficam para uma etapa posterior do jogo completo. O registro formal `RSK-##` com probabilidade, impacto, mitigação e responsável será pontuado na Fase 5.

### 9.7 Orçamento

**[PENDENTE]** Orçamento, custos de ferramentas, distribuição, licenças, serviços e contingência.

## 10. Qualidade, Testes e Lançamento

### 10.1 Matriz de QA

O template requer uma matriz de navegadores/plataformas e meta de crash-free ≥99%. **[PENDENTE]** Dispositivos, versões de navegador/wrapper, método de medição e janela de cálculo.

### 10.2 Casos de teste Gherkin

**[PENDENTE]** Casos `TST-###` em formato Dado/Quando/Então serão criados após definir mecânicas e requisitos verificáveis.

### 10.3 Playtest

Em playtests, observar se 1 puzzle, 2 combates e o encontro com o Hat cabem nos 15 min e despertam curiosidade. O objetivo é validar o prólogo e seu gancho, não as mecânicas jogáveis de dicas e Análise; estas serão testadas posteriormente no jogo completo. **[PENDENTE]** Perfil e quantidade de participantes, protocolo, consentimento, tarefas, método de medir duração e curiosidade e critérios de sucesso.

### 10.4 KPIs

**Metas de experiência confirmadas:** prólogo de 15 min com 1 puzzle, 2 combates e encontro com o Hat; prioridade em despertar curiosidade com tom melancólico. **[PENDENTE]** Definir população e método de medição do tempo (primeira jogada, mediana ou outra), tolerância aceitável, avaliação qualitativa do interesse em continuar e KPIs de aquisição, conclusão, conversão, retenção, qualidade e satisfação.

### 10.5 Checklist legal, loja, SEO e privacidade

**[PENDENTE]** Requisitos de publicação para itch.io/Steam, página e materiais de loja, SEO, avisos de conteúdo, acessibilidade, classificação e privacidade.

## 11. Requisitos Consolidados

Os requisitos a seguir registram direções confirmadas ou itens obrigatórios do template. Requisitos do framework não devem ser lidos como ADRs ou escolhas de implementação já fechadas.

### 11.1 Requisitos funcionais

| ID | Requisito | Origem/status |
|---|---|---|
| REQ-F-001 | A pessoa jogadora controla Lunara como protagonista. | Conceito confirmado. |
| REQ-F-002 | Após o encontro que encerra a demo, o Hat of Eternity acompanha Lunara no jogo completo. | USP confirmada; encontro é o último evento da demo. |
| REQ-F-003 | O Hat of Eternity funciona como sistema diegético de dicas para puzzles no jogo completo. | USP confirmada; não jogável na demo; conteúdo das dicas pendente. |
| REQ-F-004 | No jogo completo, o Hat of Eternity tem consciência de estar dentro de um jogo e quebra a quarta parede. | USP confirmada; mecânica jogável fora da demo; interações concretas pendentes. |
| REQ-F-005 | A demo gratuita para navegador inclui o Capítulo 1 jogável como prólogo com 1 puzzle e 2 combates, terminando quando Lunara encontra o Hat of Eternity. | Quantidades e encerramento confirmados; tipo de puzzle, inimigos e controle dos encontros pendentes. |
| REQ-F-006 | O jogo deve oferecer save local/offline com meta-persistência ligada à quarta parede. | Direção técnica aceita; dados, semântica e escopo da meta-persistência na demo ainda pendentes. |
| REQ-F-007 | Puzzles ambientais devem apresentar itens espalhados pelo cenário que são combinados pelo inventário para resolver o puzzle. | Gameplay confirmado; lista de itens, controles e regras específicas pendentes. |
| REQ-F-008 | No jogo completo, em meta-puzzles vinculados ao Hat, `Esc` abre um menu com `Ver dica` e `Sair`; escolher `Sair` fecha o puzzle e mantém o estado parcial para retorno. | Fora da demo; destino após sair e persistência entre sessões pendentes. |
| REQ-F-009 | No jogo completo, ao abrir o menu de um meta-puzzle com `Esc`, o Hat of Eternity oferece a opção `Ver dica`; o texto da dica só é exibido após selecioná-la. | Fora da demo; conteúdo das dicas e estado após exibição pendentes. |
| REQ-F-010 | O combate será por turnos: Lunara age, todos os inimigos agem, e o turno retorna a Lunara; conta-se 1 turno somente após o ataque de todos os inimigos. | Gameplay confirmado; ordem interna dos inimigos e interface/mapeamento pendentes. |
| REQ-F-011 | No jogo completo, a Análise do Hat custa 1 turno e aumenta em 40% o dano de Lunara apenas contra o inimigo analisado por 2 turnos ativos, a começar no próximo turno de Lunara; o contador reduz após o ataque de todos os inimigos em cada turno ativo. O efeito não acumula e, ao ser renovado, sua duração retorna a 2 turnos. | Fora da demo; exceções sem ataque inimigo e início da renovação pendentes. |
| REQ-F-012 | Os meta-puzzles vinculados ao Hat acontecem dentro do jogo completo. | Fora da demo; formato/interface in-game pendentes. |
| REQ-F-013 | No jogo completo, se a pessoa recusar a dica sem escolher `Sair`, Lunara e o Hat permanecem no meta-puzzle sem exibir o texto da dica. | Fora da demo; entrada para recusar/fechar o menu pendente. |
| REQ-F-014 | A ação de Defesa de Lunara reduz em 50% todos os ataques inimigos na fase inimiga imediatamente após a escolha e na seguinte; o contador reduz somente após o ataque de todos os inimigos em cada fase. O efeito não acumula e, ao ser renovado, sua duração retorna a 2 turnos. | Gameplay confirmado para o jogo completo; disponibilidade na demo e exceções sem ataque inimigo pendentes. |
| REQ-F-015 | Inimigos surgem aleatoriamente pelas salas, com limite de 5 por sala; o contato com um inimigo inicia combate por turnos. | Gameplay confirmado; frequência, posicionamento, reaparecimento e compatibilidade com os 2 combates da demo pendentes. |
| REQ-F-016 | Ao encostar em um inimigo, há 15% de chance de o combate incluir mais de 1 inimigo; encontros múltiplos podem ter 2 ou 3 inimigos, com máximo de 3 por combate. | Gameplay confirmado; proporção de encontros com 2 versus 3 inimigos pendente. |
| REQ-F-017 | No jogo completo, ao voltar a um meta-puzzle não concluído após sair, o Hat pergunta se Lunara quer `Continuar` de onde parou ou `Reiniciar` o puzzle; a primeira opção retoma o estado parcial e a segunda recomeça o puzzle. | Fora da demo; persistência entre sessões e alcance do reinício no inventário pendentes. |
| REQ-F-018 | Lunara vence um combate ao derrotar todos os inimigos participantes. | Gameplay confirmado; apresentação da vitória pendente. |
| REQ-F-019 | Quando o HP de Lunara chega a 0 em combate, Lunara perde e retorna ao último checkpoint. | Gameplay confirmado; HP máximo, estado restaurado e persistência do checkpoint pendentes. |
| REQ-F-020 | A demo do Capítulo 1 se encerra quando Lunara encontra o Hat of Eternity. | Encerramento narrativo confirmado; apresentação e roteiro da cena pendentes. |
| REQ-F-021 | Dicas do Hat, Análise de inimigos e menu/fluxo de meta-puzzles vinculado ao Hat não são jogáveis antes do encontro; entram apenas no jogo completo. | Corte de escopo da demo confirmado; alternativas de ajuda nos puzzles da demo pendentes. |
| REQ-F-022 | A compra do jogo-base concede uso pessoal vinculado à plataforma/conta da loja; cada DLC paga exige o jogo-base na mesma plataforma/conta da loja. | Regra de produto confirmada; condições jurídicas finais, elegibilidade entre edições e termos da loja devem constar na EULA. |

### 11.2 Requisitos não funcionais e restrições de projeto

| ID | Requisito | Origem/status |
|---|---|---|
| REQ-NF-001 | O produto é Puzzle-RPG, com prioridade maior para puzzles. | Gênero confirmado. |
| REQ-NF-002 | A apresentação do mundo é pixel art 2D em perspectiva top-down 3/4, sem projeção isométrica em losangos; a imagem anexada de *OneShot* serve apenas como referência de perspectiva. | Direção confirmada; paleta, resolução e identidade visual própria pendentes. |
| REQ-NF-003 | A demo é desktop web em 16:9; o jogo completo é Premium para desktop via wrapper Tauri ou Electron; mobile não faz parte do MVP. | Direção técnica aceita; wrapper final pendente. |
| REQ-NF-004 | Os controles-alvo incluem teclado, mouse e gamepad. | Direção técnica aceita; mapeamento pendente. |
| REQ-NF-005 | O público-alvo é 13–20 anos e a classificação indicativa escolhida é 14+. | Discovery confirmado; validação final de conteúdo pendente. |
| REQ-NF-006 | A stack-alvo é React 18+, Phaser 3.80+, TypeScript strict, Vite, Zustand, Tailwind e Tiled `.tmj`. | Direção técnica aceita; versões exatas pendentes. |
| REQ-NF-007 | Não haverá anúncios nem dark patterns. | Modelo comercial confirmado. |
| REQ-NF-008 | React não manipula GameObjects do Phaser; Phaser não importa React; lógica determinística pura vive em `src/core/`. | Restrição arquitetural explícita. |
| REQ-NF-009 | O GDD deve registrar alvos de performance: TTI <3 s desktop, bundle gzip <500 KB sem Phaser, draw calls <100 e memória <256 MB; FPS ainda precisa de alvo. | Critérios quantitativos do template, sujeitos a validação técnica. |
| REQ-NF-010 | O GDD deve especificar WCAG 2.2, contraste ≥4.5:1, remapeamento, suporte a daltonismo, reduced motion, legendas, fotossensibilidade e expansão de texto ≥30%. | Critérios do template; implementação/testes pendentes. |
| REQ-NF-011 | O GDD deve definir QA por navegador/plataforma e meta crash-free ≥99%. | Critério do template; matriz e medição pendentes. |
| REQ-NF-012 | O Capítulo 1 da demo deve ter duração-alvo de 15 min. | Meta de experiência confirmada; população, método de medição e tolerância pendentes. |
| REQ-NF-013 | Cada asset próprio ou assistido por IA deve ter registro de autoria, origem, ferramenta/versão quando aplicável, direitos dos insumos e permissão de uso comercial antes da distribuição. | Política de produção confirmada; ferramentas/modelos e condições aplicáveis pendentes por asset. |

### 11.3 Matriz inicial de rastreabilidade

| Mecânica/recurso | Requisito relacionado | Tarefa | Teste | Situação |
|---|---|---|---|---|
| MEC-001 — puzzle ambiental com combinação de itens | REQ-F-007 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após definir regras e controles | Itens espalhados e combinação pelo inventário confirmados; regras específicas pendentes. |
| MEC-002 — dicas do Hat | REQ-F-003, REQ-F-009, REQ-F-013, REQ-F-021 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após definir conteúdo e fechamento do menu | Só jogo completo: `Esc` oferece `Ver dica`; texto oculto até a escolha. Não validar como mecânica jogável na demo. |
| MEC-003 — menu do meta-puzzle, saída e retorno | REQ-F-008, REQ-F-009, REQ-F-012, REQ-F-013, REQ-F-017, REQ-F-021 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após definir destino e persistência | Só jogo completo: `Sair` fecha o puzzle com estado parcial retido; ao retornar, Hat oferece `Continuar` ou `Reiniciar`. |
| MEC-004 — quebra da quarta parede do Hat | REQ-F-004, REQ-F-021 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após definir interações | Consciência do Hat confirmada; mecânica jogável só no jogo completo. |
| MEC-005 — combate em turnos | REQ-F-010, REQ-F-018, REQ-F-019 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após definir HP máximo e estado do checkpoint | Ciclo Lunara → todos os inimigos → Lunara; vitória ao derrotar todos; com HP de Lunara em 0, retorna ao último checkpoint. Valores de HP e dados restaurados pendentes. |
| MEC-006 — análise de fraquezas | REQ-F-011, REQ-F-021 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após balanceamento | Só jogo completo: custo de 1 turno, bônus de 40% contra o alvo por 2 turnos ativos; não incluir no combate da demo. |
| MEC-007 — defesa | REQ-F-014 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após balanceamento | Redução de 50% contra os ataques de todos os inimigos na fase imediata e na seguinte, com renovação sem acumular; contador avança após a fase inimiga completa. |
| MEC-008 — encontros aleatórios por contato | REQ-F-015, REQ-F-016 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### após definir regras de geração | Máximo de 5 por sala, contato que inicia combate, chance de 15% de encontro múltiplo e encontros de 2 ou 3 inimigos (máximo 3 por combate) confirmados; proporção entre esses grupos pendente. |
| Demo do Capítulo 1 | REQ-F-005, REQ-F-020, REQ-F-021, REQ-NF-012 | **[PENDENTE]** BKL-### na Fase 5 | **[PENDENTE]** TST-### e playtest após definir medição/release | Prólogo de 15 min com 1 puzzle, 2 combates e encontro final com o Hat; objetivo despertar curiosidade. Tipo do puzzle, limite de encontros e método de medição pendentes. |
| Save local/meta-persistência | REQ-F-006 | **[PENDENTE]** BKL-### após ADR de save | **[PENDENTE]** TST-### após definir esquema e migração | Direção confirmada; implementação pendente. |
| Registro de direitos dos assets próprios/IA | REQ-NF-013 | **[PENDENTE]** BKL-### quando forem produzidos assets | **[PENDENTE]** TST/auditoria de saída antes da distribuição | Política de criação pelo responsável ou com assistência de IA confirmada; registro da ferramenta, termos e insumos obrigatório por asset. |

## 12. Premissas, Riscos Abertos e Perguntas Pendentes

### Premissas

- **[SUPOSIÇÃO] Mitigação de produção a validar:** definir critérios de saída por milestone, já que não há prazo fixado (Seção 9.6). O corte da demo para 1 puzzle e 2 combates está confirmado; os critérios de saída ainda são proposta de planejamento.

Nenhuma premissa material de gameplay foi adicionada neste snapshot. Resumos narrativos foram redigidos a partir das decisões registradas. Qualquer nova inferência deverá ser marcada como **[SUPOSIÇÃO]** e listada aqui antes de ser tratada como requisito.

### Riscos

**[RISCO]** Equipe de uma pessoa sem data limite para a demo pode levar ao crescimento contínuo do escopo e atrasar um vertical slice concluído. A mitigação proposta na Seção 9.6 permanece **[SUPOSIÇÃO]**. **[RISCO]** Encontros aleatórios podem produzir mais de 2 combates ou exceder o alvo de 15 min; o limite e o método de medição ainda não estão definidos. **[DECIDIDO]** A demo é prólogo focado em despertar curiosidade e não testa as mecânicas do Hat; **[RISCO]** residual: não sabemos ainda se o encontro final motiva o público a continuar, nem quando as mecânicas do Hat serão testadas no jogo completo. Probabilidade, impacto, responsável e demais riscos serão pontuados formalmente na Fase 5; esta análise preliminar não é uma estimativa de prazo.

### Perguntas pendentes do Bloco D — Gameplay

1. **Detalhes dos puzzles:** a demo inclui **1 puzzle**; seu tipo e suas regras específicas ainda estão **[PENDENTE]**. No projeto, puzzles ambientais combinam itens pelo inventário; já os meta-puzzles vinculados ao Hat só entram no jogo completo. `Esc` abre um menu com `Ver dica` e `Sair`; o texto só aparece após escolher `Ver dica`. `Sair` fecha o puzzle e mantém o estado parcial para o retorno; então o Hat pergunta se Lunara quer `Continuar` de onde parou ou `Reiniciar`. Recusar a dica sem sair mantém Lunara e o Hat no puzzle. **[PENDENTE]** Receitas/regras específicas dos itens, layout e entrada para fechar o menu sem selecionar, estado após visualizar a dica, destino após sair, persistência entre sessões e impacto de reiniciar no inventário.
2. **Detalhes do combate/encontros:** a demo terá **2 combates**. Inimigos surgem aleatoriamente nas salas (máximo 5 por sala); o contato inicia combate, com 15% de chance de incluir mais de 1 inimigo. **[PENDENTE]** Se são 2 encontros distintos na rota principal ou limite absoluto por tentativa, e como a geração aleatória/repetição após derrota respeitará esse escopo. Encontros múltiplos podem ter 2 ou 3 inimigos, com máximo de 3 por combate. A rodada é Lunara → todos os inimigos → Lunara, com 1 turno contado somente após o ataque de todos os inimigos. No jogo completo, a Análise do Hat (+40% contra o inimigo analisado por 2 turnos) e a Defesa de Lunara (−50% de todos os ataques inimigos por 2 turnos) não acumulam; a Análise fica fora da demo, e a disponibilidade da Defesa nela ainda está **[PENDENTE]**; renová-las redefine a duração para 2 turnos. Defesa protege a fase inimiga imediata e a seguinte; Análise começa no próximo turno de Lunara e dura 2 turnos ativos, descontados após a fase inimiga completa. **[PENDENTE]** Proporção de encontros com 2 versus 3 inimigos, regras de surgimento, ordem interna dos inimigos, contagem em rodadas sem ataques e início da Análise renovada.
3. **Vitória/derrota:** Lunara vence quando derrota todos os inimigos; quando seu HP chega a 0, perde e retorna ao último checkpoint. **[PENDENTE]** HP máximo, recuperação e o que o checkpoint restaura (puzzles, inventário, inimigos, recursos), se há tela de Game Over e se existem múltiplos finais ligados à relação entre Lunara e o Hat.
4. Como será a progressão — capítulos/regiões/hubs — e existirão recursos, moeda, loja ou colecionáveis?
5. Além de `Ver dica` no menu de `Esc` dos meta-puzzles, haverá dicas progressivas? O uso frequente terá custo ou consequências narrativas?

### Outros itens pendentes do Discovery e das fases seguintes

- **Bloco E:** pixel art top-down 3/4 confirmada com referência visual de *OneShot* apenas para perspectiva; curiosidade e melancolia confirmadas para a demo. Origem própria/assistência de IA definida para assets; ferramentas/modelos, termos comerciais das saídas, direitos dos insumos, cena do encontro, narrativa, paleta, assets específicos e áudio permanecem pendentes.
- **Bloco F:** equipe de uma pessoa em dedicação integral e ausência de prazo fixo confirmadas; demo como prólogo de 15 min com 1 puzzle, 2 combates e encontro final com o Hat, para despertar curiosidade. Dicas, Análise e meta-puzzles vinculados ao Hat ficam para o jogo completo. Tipo do puzzle, tipos de inimigos, regra de geração dos dois combates, forma de medir duração, horas semanais exatas, orçamento e KPIs restantes pendentes.
- **Fase 2:** Game Brief de 1 página e aprovação explícita.
- **Fase 3:** ADRs técnicos, escolha do wrapper e decisões de integração/save.
- **Fases 4–6:** GDD completo, roadmap/backlog e auditoria formal.

## 13. Apêndices

### A. Glossário

| Termo | Definição neste projeto |
|---|---|
| Hat of Eternity | Chapéu mágico senciente que acompanha Lunara, ajuda com dicas de puzzles e sabe estar dentro de um jogo. |
| Quebra da quarta parede | Consciência e interação narrativa do Hat com o fato de a experiência ser um jogo; formas concretas de interação ainda pendentes. |
| Meta-persistência | Direção técnica aceita para save offline associada à quarta parede; quais eventos e estados persistem ainda não foram especificados. |
| Wrapper desktop | Aplicação desktop baseada em Tauri ou Electron para distribuir o jogo completo; escolha ainda pendente. |
| Tiled `.tmj` | Formato de arquivo de mapa aceito como direção técnica. |

### B. Referências

- *OneShot* — imagem fornecida na entrevista como referência para perspectiva/câmera top-down 3/4. Pixel art 2D foi escolhida separadamente. A captura não integra os assets do projeto; a referência não implica adoção de conteúdo visual, narrativa ou mecânicas específicas.

### C. Créditos e licenças

**Modelo de direitos confirmado em 02/12/2026:** jogo comercial proprietário, sem licença aberta para código, documentação ou assets próprios do repositório; não criar licença aberta genérica. O jogo completo será Premium de compra única e expansões/DLCs serão pagas. O jogo-base concede uso pessoal vinculado à plataforma/conta da loja; cada DLC exige o jogo-base na mesma loja/conta. Redação jurídica da EULA e demais termos comerciais permanecem **[PENDENTE]**. Sobre `uploads/image-1.png`, o responsável declara deter os direitos da imagem e autoriza sua publicação no GitHub e redistribuição comercial; ela permanece somente como referência visual, não como asset selecionado para o build. A política de assets é criação pelo responsável do projeto ou com assistência de IA; ferramentas/modelos, termos comerciais das saídas, direitos dos insumos, inventário final de assets/fontes/áudio e créditos continuam **[PENDENTE]** para cada material antes de sua distribuição.

### D. Relatório de auditoria

**Auditoria preliminar do snapshot — não substitui a auditoria formal da Fase 6.**

| Verificação | Estado | Observação |
|---|---|---|
| Decisões dos Blocos A–C registradas | ✔ | Visão, gênero, USP, público, ClassInd, modelo comercial e direções técnicas constam neste documento. Gameplay do Bloco D está parcialmente registrado. |
| Quatro direções técnicas do Bloco C registradas | ✔ | Plataforma, dispositivos de entrada, save/meta-persistência e stack foram registrados como direções aceitas. |
| Discovery concluído | ✖ | Bloco D está em andamento; Blocos E e F estão pendentes. |
| Game Brief aprovado explicitamente | ✖ | Ainda não preparado nem submetido à aprovação. |
| ADRs React + Phaser concluídos | ✖ | Planejados para a Fase 3. |
| GDD completo e verificável | ✖ | Este arquivo é parcial e contém pendências. |
| Roadmap, backlog e riscos validados | ✖ | Planejados para a Fase 5. |
| Auditoria formal de qualidade da Fase 6 | ✖ | Ainda não executada. |
