# Game Brief — Chronics of Lunara

> **Versão:** 0.2.0 · **Data:** 2026-11-25 · **Status:** Em revisão, aguardando aprovação · **Fonte:** [GDD parcial v1.19](Chronics-of-Lunara/GDD-Chronics-of-Lunara-parcial.md)

## Conceito

**Puzzle-RPG 2D em pixel art, top-down 3/4.** Lunara é transportada para outro mundo. A demo é um prólogo de 15 min com **1 puzzle e 2 combates**; termina quando Lunara encontra o **Hat of Eternity**. Seu foco é **despertar curiosidade**, com melancolia na atmosfera. No jogo completo, o chapéu senciente acompanha Lunara, oferece dicas e analisa inimigos; sabe que está dentro de um jogo.

## Público, plataforma e distribuição
alteração

- **Público:** 13–20 anos, fãs de jogos indie narrativos, puzzles e RPG; classificação indicativa pretendida **14+**, sujeita à revisão do conteúdo final.
- **Demo:** gratuita, desktop web em 16:9, Capítulo 1 com **1 puzzle, 2 combates** e duração-alvo de **15 min**; publicação prevista no itch.io. Controles-alvo: teclado, mouse e gamepad.
- **Jogo completo:** premium para desktop, via itch.io e/ou Steam; wrapper Tauri ou Electron ainda não decidido. Mobile não entra no MVP.

## Pilares propostos — [SUPOSIÇÃO], sujeitos à sua aprovação

1. **Curiosidade com melancolia:** a demo prepara o encontro final sem revelar o diferencial jogável do Hat antes da hora.
2. **Puzzles em primeiro plano:** o projeto prioriza desafios de raciocínio; a demo contém 1 puzzle, cujo tipo e solução ainda são **[PENDENTE]**.
3. **Combate como contraste:** a demo contém 2 combates em turnos com consequências claras, sem deslocar o foco dos puzzles.
4. **Hat como diferencial do jogo completo:** dicas diegéticas, Análise de inimigos e quebra da quarta parede após o encontro; **não são mecânicas jogáveis da demo**.

## Loop e escopo da demo

**Confirmado:** explorar o cenário, resolver **1 puzzle** e passar por **2 combates** até o encontro que encerra a demo. Em combate, Lunara vence ao derrotar todos os inimigos ou perde ao chegar a **0 HP**, retornando ao último checkpoint. Inimigos surgem nas salas e o contato inicia o combate. A ordem dos trechos, a solução do puzzle e o tempo de cada segmento ainda estão **[PENDENTE]**.

**[PENDENTE] Detalhes de implementação do recorte aprovado:** tipo do puzzle (ambiental ou outro), inimigos, ações da demo (inclusive se `Defender` está disponível), funcionamento do checkpoint e como conciliar o surgimento aleatório com os 2 combates previstos. Nenhuma dessas opções foi promovida a decisão.

**Fora da demo — confirmado:** menu de meta-puzzles ligado ao Hat (`Ver dica`/`Sair`), retomada desses puzzles com o Hat, dicas diegéticas, Análise em combate e habilidades jogáveis de quarta parede. Sem anúncios ou versão mobile no MVP.

## Restrições, riscos e próximos alinhamentos

- **Produção:** uma pessoa em dedicação integral; **sem prazo de lançamento definido**. Roadmap por marcos e critérios de saída, não por datas inventadas. Stack-alvo: React + Phaser + TypeScript + Vite; origem e licenças dos assets ainda **[PENDENTE]**. A imagem de *OneShot* anexada serve apenas como referência de perspectiva, não como asset.
- **[DECIDIDO]** A demo é um prólogo para despertar curiosidade: não precisa testar as mecânicas jogáveis do Hat. **[RISCO]** O interesse em continuar após o encontro final ainda precisa ser observado em playtest; dicas e Análise serão testadas posteriormente no jogo completo.
- **[RISCO]** O surgimento aleatório pode gerar mais de 2 combates ou estender a sessão além de 15 min. **[PENDENTE]** Regra de limite de encontros e ritmo. **[SUPOSIÇÃO]** Medir o alvo como mediana da primeira jogada; confirmar o método.
- **[PENDENTE]** Tipo do puzzle, inimigos, roteiro do encontro, paleta, áudio, HP máximo, estado restaurado no checkpoint, ações da demo e medição do tempo. Essas lacunas não são requisitos aprovados.

**Gate de aprovação:** você aprova este Game Brief corrigido (1 puzzle, 2 combates, prólogo de curiosidade) e os pilares propostos? A mediana de primeira jogada continua **[SUPOSIÇÃO]** até sua confirmação. Só seguirei à arquitetura e ao GDD completo após sua aprovação explícita; ajustes são bem-vindos.
