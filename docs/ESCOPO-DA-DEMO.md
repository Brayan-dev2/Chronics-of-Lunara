# Escopo da demo — Capítulo 1

> **Estado:** derivado do [GDD parcial v1.22](../GDD-Chronics-of-Lunara-parcial.md) · **Data:** 2026-12-02 · **Não é uma especificação final aprovada**

## Objetivo e limite

**[DECIDIDO]** A demo é um **prólogo** para despertar curiosidade, com melancolia na atmosfera. Contém **1 puzzle** e **2 combates**, tem duração-alvo de **15 min** e termina quando Lunara encontra o **Hat of Eternity**. É gratuita para navegador desktop; há uma pessoa em dedicação integral e **não há data de lançamento definida**.

| Aspecto | Regra confirmada | Rastreabilidade |
|---|---|---|
| Conteúdo | 1 puzzle, 2 combates e encontro final com o Hat | `REQ-F-005`, `REQ-F-020` |
| Duração | 15 min como alvo; forma de medir ainda não decidida | `REQ-NF-012` |
| Formato | Desktop web em 16:9, pixel art top-down 3/4; teclado, mouse e gamepad são controles-alvo | `REQ-NF-002` a `REQ-NF-004` |
| Combate | Turnos seguem Lunara → todos os inimigos → Lunara; um turno é contado após a fase de todos os inimigos | `REQ-F-010` |
| Vitória/derrota | Vitória após derrotar todos os inimigos; HP de Lunara em 0 causa retorno ao último checkpoint | `REQ-F-018`, `REQ-F-019` |
| Hat | O encontro encerra a demo; dicas, Análise e menu de meta-puzzles do Hat não são jogáveis antes disso | `REQ-F-020`, `REQ-F-021` |

## Encontros: regra do projeto × limite da demo

O GDD registra inimigos surgindo aleatoriamente nas salas, com **até 5 por sala**; o contato inicia o combate. Há **15% de chance** de um encontro incluir mais de um inimigo; nesse caso, são **2 ou 3**, com **máximo de 3 por combate** (`REQ-F-015`, `REQ-F-016`). Esses valores não definem por si só como a demo termina com 2 combates. **[PENDENTE]** Decidir se são dois encontros distintos na rota de conclusão ou um limite absoluto por tentativa, como funcionam encontros opcionais e o que acontece após uma derrota e repetição. Não alterar a chance de 15% para contornar a pendência sem nova decisão.

## Fora da demo — confirmado

O Hat aparece no encontro final, **sem uso jogável** de dicas diegéticas, Análise de fraquezas, menu `Ver dica`/`Sair` dos meta-puzzles vinculados ao Hat ou mecânicas da quarta parede. Esses sistemas pertencem ao jogo completo. Mobile e anúncios também estão fora do MVP.

## Decisões necessárias antes de implementar

| Ponto | O que falta decidir | Quando validar |
|---|---|---|
| Puzzle | Tipo, regras, itens (se houver), solução, feedback e critério de conclusão | Antes de implementar o puzzle |
| Combates | Tipos de inimigos, ações disponíveis na demo (inclusive Defesa), HP/dano e regra dos dois encontros | Antes do protótipo de combate |
| Checkpoint | Onde é ativado, HP/itens/puzzles restaurados e comportamento após repetir combate | Antes de implementar retry e save |
| Ritmo | Ordem do puzzle e dos combates, duração de cada trecho e método para medir o alvo de 15 min | Antes do playtest da demo |
| Encerramento | Cena/diálogo do encontro com o Hat e transição para os créditos ou página do jogo completo | Antes do vertical slice |

As contagens e o encerramento acima estão confirmados; o **tipo do puzzle, Defesa na demo, valores de balanceamento e métrica de tempo não estão**. Consulte [Decisões e pendências](DECISOES-E-PENDENCIAS.md) antes de transformar propostas em tarefas.
