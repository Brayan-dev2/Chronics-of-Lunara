# Chronics of Lunara

> Puzzle-RPG 2D em pixel art · **Em desenvolvimento** · Documentação de design em revisão

Lunara é transportada para outro mundo em uma aventura top-down com puzzles, encontros e combate em turnos. A demo planejada é um prólogo de aproximadamente **15 minutos**, com **1 puzzle e 2 combates**, que termina quando Lunara encontra o **Hat of Eternity**. O objetivo do prólogo é despertar curiosidade, com uma atmosfera de melancolia.

No jogo completo, o Hat passa a acompanhar Lunara: oferece dicas diegéticas, analisa inimigos e quebra a quarta parede. Essas mecânicas **não são jogáveis na demo**; o encontro com o Hat é seu encerramento narrativo.

## Estado do repositório

Este repositório contém **documentação e uma imagem de referência**, mas **ainda não contém código executável nem uma demo publicada**. Por isso, não há comandos de instalação ou instruções para jogar neste momento. As tecnologias abaixo são um plano, **não dependências já instaladas**.

| Documento | O que contém | Estado |
|---|---|---|
| [Game Brief](Game-Brief-Chronics-of-Lunara.md) | Conceito, recorte da demo, pilares propostos e riscos | **v0.2.0 — em revisão; não aprovado** |
| [GDD parcial](GDD-Chronics-of-Lunara-parcial.md) | Decisões de design, requisitos rastreáveis e questões em aberto | **v1.19 — Discovery em andamento; não é o GDD final** |

O [índice em `docs/readme.md`](docs/readme.md) reúne o escopo da demo, o registro de decisões, o roadmap preliminar e o inventário de assets e direitos.

As decisões marcadas como `[SUPOSIÇÃO]` ou `[PENDENTE]` nesses documentos **não devem ser interpretadas como funcionalidades aprovadas**. O GDD completo será redigido somente após a aprovação explícita do Game Brief e a definição das lacunas críticas.

## Escopo e distribuição previstos

- **Demo:** gratuita para navegador desktop, em 16:9, com publicação prevista via itch.io; 1 puzzle, 2 combates e encontro final com o Hat. Duração-alvo: 15 minutos, ainda sem método de medição definido.
- **Jogo completo:** produto premium para desktop, com distribuição prevista via itch.io e/ou Steam; wrapper Tauri ou Electron ainda não escolhido.
- **Fora do MVP:** versão mobile, anúncios e mecânicas jogáveis do Hat. Público-alvo: 13–20 anos; classificação indicativa pretendida: **14+**, sujeita à avaliação do conteúdo final.
- **Produção:** uma pessoa em dedicação integral, **sem data de lançamento anunciada**. O planejamento será por marcos e critérios de conclusão, não por prazos inventados.

## Tecnologias planejadas

React, Phaser 3, TypeScript em modo strict e Vite; Zustand para estado da interface, Tailwind para UI e Tiled (`.tmj`) para mapas. A arquitetura e as versões exatas serão consolidadas no GDD e validadas na implementação. A perspectiva visual é **top-down 3/4**, não isométrica em losangos.

## Pontos ainda em definição

O tipo do puzzle da demo, os tipos de inimigos, as ações disponíveis nos dois combates, como limitar encontros aleatórios, as regras de checkpoint, a paleta e o áudio ainda precisam de especificação. Consulte o [GDD parcial](GDD-Chronics-of-Lunara-parcial.md) para o histórico das decisões e o registro completo das pendências.

## Referências, assets e licença

*OneShot* é referência **apenas de perspectiva**. A captura em `uploads/image-1.png` é uma imagem de terceiro usada como referência, **não um asset do jogo**; sua permissão de redistribuição deve ser verificada antes de mantê-la em um repositório público. O projeto não deve reutilizar personagens, tiles ou imagens de terceiros sem licença compatível.

**Licença do repositório ainda não definida.** Ser público no GitHub não concede, por si só, permissão para reutilizar código, documentação, imagens ou áudio. Código e assets poderão ter licenças distintas; a escolha cabe à pessoa responsável pelo projeto.
