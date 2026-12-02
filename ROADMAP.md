# Roadmap preliminar

> **Estado:** [SUPOSIÇÃO] — proposta de planejamento, **não aprovada** · **Data:** 2026-12-02 · **Fonte:** [GDD parcial v1.19](../GDD-Chronics-of-Lunara-parcial.md)

A demo é um prólogo desktop web de **15 min**, com **1 puzzle e 2 combates**, terminando no encontro com o Hat. O projeto tem uma pessoa em dedicação integral e **nenhuma data de lançamento definida**. Portanto, os marcos abaixo descrevem **ordem e critérios de saída**, não semanas, orçamento ou promessas de release.

## Dependência inicial

**Gate:** aprovar ou ajustar explicitamente o [Game Brief](../Game-Brief-Chronics-of-Lunara.md). Até lá, os pilares, o tipo do puzzle, as ações do combate da demo e o método de medir os 15 min continuam sem validação. Os marcos são propostas, não tarefas autorizadas como requisito final.

| Marco proposto | Objetivo | Critério de saída sugerido |
|---|---|---|
| **Protótipo** | Validar o loop básico sem produção extensa de conteúdo | Lunara se move; um puzzle demonstrável tem início e conclusão; combate por turnos permite vencer e testar o retorno ao checkpoint quando HP chega a 0. Tipo do puzzle e valores de HP/dano precisam de decisão antes da implementação. |
| **Vertical Slice** | Polir um trecho representativo da demo | Um trecho com puzzle ou combate comunica o clima de curiosidade/melancolia, controles são testáveis e a direção pixel art top-down está legível. Confirmar quais elementos compõem esse trecho antes de produzi-lo. |
| **Alpha da demo** | Integrar o prólogo completo | A rota prevista contém 1 puzzle, 2 combates e o encontro final com o Hat; dicas e Análise do Hat não aparecem como gameplay. A regra de encontros evita contradizer os dois combates previstos. |
| **Beta da demo** | Testar e corrigir antes de publicar | Playtest verifica tempo de conclusão e interesse em continuar após o encontro; derrotas retornam ao checkpoint; problemas críticos de navegação, acessibilidade e compatibilidade com os navegadores-alvo são registrados e tratados. Metas numéricas dependem de definição prévia. |
| **Release da demo** | Publicar a versão gratuita quando os critérios forem cumpridos | Build jogável, créditos e licenças dos assets verificados, página de distribuição preparada e documentação atualizada. O destino previsto é itch.io; nenhuma data foi prometida. |

## Depois da demo: jogo completo

**[DECIDIDO]** Dicas diegéticas do Hat, Análise de inimigos, meta-puzzles com `Ver dica`/`Sair` e quebra da quarta parede jogável são conteúdo do jogo completo. O produto premium prevê distribuição desktop via itch.io e/ou Steam; wrapper Tauri ou Electron ainda está **[PENDENTE]**. Não há cronograma ou custo aprovados para essa etapa.

## Riscos e decisões bloqueadoras

- **[PENDENTE]** Como conciliar surgimento aleatório de inimigos, até 5 por sala e 15% de chance de grupo com os **2 combates** planejados para a demo.
- **[PENDENTE]** Qual é o puzzle único, o que o checkpoint restaura, quais ações Lunara usa na demo e qual medição define sucesso para os 15 min.
- **[RISCO]** Sem critérios de saída, a produção individual com prazo aberto pode acumular conteúdo não essencial. O recorte de 1 puzzle e 2 combates está decidido; a sequência de marcos acima ainda precisa de aprovação.
- **[DECIDIDO]** A demo serve para despertar curiosidade, não para testar as habilidades jogáveis do Hat. O interesse gerado pelo encontro final pode ser avaliado no playtest; os sistemas do Hat precisam de teste posterior no jogo completo.

Atribuir estimativas, donos de tarefa, dependências, Gantt e backlog MoSCoW **após** o Brief aprovado e a definição do puzzle/combates, conforme o processo descrito no GDD. Não interpretar esta proposta como o roadmap final da Fase 5.
