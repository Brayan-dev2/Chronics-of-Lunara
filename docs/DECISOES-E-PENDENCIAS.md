# Decisões e pendências

> **Atualizado em:** 2026-12-02 · **Fonte:** [GDD parcial v1.22](../GDD-Chronics-of-Lunara-parcial.md) e [Game Brief v0.5.0](../Game-Brief-Chronics-of-Lunara.md) · **Registro de apoio, não substitui o GDD**

O **Game Brief ainda não foi aprovado**. Use este arquivo para localizar decisões e questões abertas; se houver divergência, o GDD parcial e a confirmação explícita da pessoa responsável pelo projeto prevalecem. Não transforme um item `[SUPOSIÇÃO]` ou `[PENDENTE]` em requisito confirmado por conveniência.

## Decisões confirmadas

| Tema | Decisão | Onde verificar |
|---|---|---|
| Conceito | Puzzle-RPG com prioridade para puzzles; Lunara é transportada para outro mundo | GDD §§ 1.1–1.3 |
| Visual | Pixel art 2D top-down 3/4, não isométrica em losangos; *OneShot* apenas como referência de perspectiva | `REQ-NF-002` |
| Demo | Prólogo desktop web gratuito de 15 min: **1 puzzle, 2 combates**, encontro com o Hat ao final; foco em curiosidade e melancolia | `REQ-F-005`, `REQ-F-020`, `REQ-NF-012` |
| Combate | Lunara age, todos os inimigos agem, então conta-se um turno; derrotar todos vence, HP de Lunara em 0 retorna ao último checkpoint | `REQ-F-010`, `REQ-F-018`, `REQ-F-019` |
| Encontros | Inimigos surgem aleatoriamente, até 5 por sala; contato inicia combate; 15% de chance de grupo com 2 ou 3 inimigos, máximo 3 por combate | `REQ-F-015`, `REQ-F-016` |
| Hat | Dicas, Análise, menu de meta-puzzles e quarta parede jogável entram no **jogo completo**, não na demo | `REQ-F-002` a `REQ-F-004`, `REQ-F-021` |
| Produto | Demo prevista para itch.io; jogo completo premium para desktop, sem anúncios ou mobile no MVP | GDD §§ 1.3, 8.1–8.3 |
| Produção | Uma pessoa em dedicação integral; **sem prazo de lançamento definido** | GDD § 9.1 |
| Direitos/licença | Modelo comercial proprietário, sem licença aberta para materiais próprios. Jogo-base Premium de compra única com uso pessoal vinculado à loja; DLC paga exige jogo-base na mesma loja/conta. Direitos comerciais da captura de referência declarados pelo titular. | GDD §§ 8.1–8.2, REQ-F-022 e 13.C; `docs/ASSETS-E-DIREITOS.md` |
| Criação de assets | Produzidos pelo responsável do projeto ou com assistência de IA; verificar termos de cada ferramenta, saídas e insumos antes da distribuição comercial. | GDD §§ 5.4, 6.2, 6.4 e 13.C; `docs/ASSETS-E-DIREITOS.md` |

A **Análise do Hat** no jogo completo custa uma ação de Lunara e concede +40% de dano contra um alvo por 2 turnos ativos, começando no próximo turno de Lunara. A **Defesa** reduz em 50% os ataques de todos os inimigos na fase imediata e na seguinte. Os efeitos não acumulam e podem ser renovados. A disponibilidade da Defesa **na demo** não foi decidida (`REQ-F-011`, `REQ-F-014`).

## Propostas ainda não aprovadas

- **[SUPOSIÇÃO]** Os quatro pilares formulados no Game Brief precisam de aprovação explícita.
- **[SUPOSIÇÃO]** Usar a mediana da primeira jogada para avaliar o alvo de 15 min; método e tolerância continuam em aberto.
- **[SUPOSIÇÃO]** Definir critérios de saída por marco de produção para limitar aumento de escopo sem data final (GDD § 9.6).

## Pendências prioritárias

| Decisão | Impacto | Responsável pela decisão | Validar antes de |
|---|---|---|---|
| Aprovar/ajustar Game Brief e pilares | Libera ADRs e redação do GDD final | Pessoa responsável pelo projeto | Fase 3 do processo do GDD |
| Definir o puzzle único da demo | Level design, inventário, tutorial e assets | Pessoa responsável pelo projeto | Implementação do puzzle |
| Conciliar 2 combates da demo com surgimento aleatório e 15% de grupos | Duração, balanceamento e repetição após derrota | Pessoa responsável pelo projeto | Protótipo de encontros |
| Definir ações de combate da demo, HP/dano e estado do checkpoint | Interface, regras e testes de derrota | Pessoa responsável pelo projeto | Protótipo de combate/save |
| Medir os 15 min e avaliar curiosidade no encontro final | Critérios de playtest e qualidade | Pessoa responsável pelo projeto | Playtest do vertical slice |
| Definir paleta/áudio e registrar ferramenta/termos/insumos de cada asset com IA | Direção visual/sonora e direitos comerciais por arquivo | Pessoa responsável pelo projeto | Antes da geração e distribuição de cada asset |
| Escolher wrapper desktop e escopo de backend/telemetria | ADRs, privacidade e custos do jogo completo | Pessoa responsável pelo projeto | Arquitetura do jogo completo |
| Redigir EULA/termos do jogo-base e das DLCs | Direitos de uso, requisitos do jogo-base, plataformas, updates e vendas | Pessoa responsável pelo projeto | Antes da venda ou distribuição comercial |

**[RISCO]** O prólogo não testa as habilidades jogáveis do Hat por decisão de produto; o que precisa de validação é se o encontro final desperta interesse em continuar. **[RISCO]** Encontros aleatórios podem aumentar o número de combates ou ultrapassar os 15 min. Os riscos ainda não têm probabilidade/impacto pontuados no GDD parcial.
