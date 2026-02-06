# Arquitetura de dados e estados do jogo (conceitual)

Este documento detalha a arquitetura de dados, a máquina de estados e as responsabilidades lógicas do jogo, com foco em determinismo por seed, consistência interna e robustez.

## Estado central (GameState)

Um único objeto representa todo o universo do jogo. Esse objeto é o que se **serialize** e se **persist** (ex.: localStorage).

### Campos principais

- `seed`: string numérica de 10 dígitos que define o universo (deterministic).
- `currentRound`: inteiro de 1 a 38.
- `teams`: lista de 20 objetos `Team`.
- `fixtures`: lista completa do campeonato (turno + returno).
- `standings`: classificação atual (derivada ou persistida).
- `bankroll`: saldo atual do jogador.
- `bets`: lista de apostas (pendentes e resolvidas).
- `financialHistory`: totais de apostado, ganho, perdido e lucro líquido.
- `matchResults`: resultados já simulados por rodada.
- `statsUnlocked`: booleano (true a partir da rodada 4).
- `bettingUnlocked`: booleano (true a partir da rodada 4).
- `lastRoundSummary`: resumo curto da rodada anterior (positivo, neutro, negativo).

> O `GameState` é a única fonte de verdade. `serialize` e `persist` sempre guardam/restauram esse objeto completo.

## Estruturas de dados essenciais

### 1) `Team`

Representa um time com força oculta e histórico.

**Campos:**
- `id`
- `name`
- `strength` (oculto)
- `history`: lista de resultados (V/E/D + placar)
- `form`: últimos 5 jogos, representando a `trend`

### 2) `Fixture`

Representa uma partida agendada no campeonato.

**Campos:**
- `round`
- `homeTeamId`
- `awayTeamId`
- `result`: `null` até a simulação
- `score`: `null` até a simulação
- `odds`: `{ homeWin, draw }` (geradas via seed, 1.01 a 1.60)

### 3) `Bet`

Representa uma aposta do jogador.

**Campos:**
- `fixtureId`
- `selection`: `homeWin` ou `draw`
- `stake`: valor apostado
- `odd`
- `status`: `pending` | `won` | `lost`
- `payout`: valor de retorno (se ganhou)

## Máquina de estados do jogo

### Estados principais

1. **Init**
   - Jogador escolhe gerar seed ou carregar seed.
2. **Setup**
   - Geração de times, fixtures, odds e standings iniciais.
3. **PreRound**
   - Exibe rodada, standings e bankroll.
4. **ObservationOnly (rodadas 1–3)**
   - Apostas e estatísticas bloqueadas.
5. **BettingEnabled (rodadas 4–38)**
   - Apostas e estatísticas liberadas.
6. **RoundSimulation**
   - Simula jogos, atualiza standings e histórico.
7. **PostRoundSummary**
   - Resumo da rodada e impacto no bankroll.
8. **EndSeason**
   - Compara bankroll com meta (>= 2000).
9. **Bankrupt**
   - bankroll = 0 → reinício obrigatório com nova seed.

## Componentes lógicos (responsabilidades)

### RNG determinístico

- `seededRng(seed)` gera números pseudoaleatórios determinísticos.
- Tudo que envolve aleatoriedade usa esse gerador.

### Generator (Setup)

- Gera nomes dos times.
- Atribui força oculta.
- Cria `fixtures`.
- Define `odds` com base na seed.

### Simulator

- Calcula resultado do jogo com força, casa e RNG.
- Determina placar.
- Atualiza `matchResults` e `history`.

### Standings Engine

- Recalcula standings a cada rodada.
- Aplica critérios de desempate:
  1. Pontos
  2. Saldo de gols
  3. Gols marcados
  4. Ordem alfabética

### Betting Engine

- Valida apostas (1 a 3 por rodada).
- Bloqueia apostas em partidas já simuladas.
- Calcula resultado e `payout`.
- Atualiza bankroll e histórico financeiro.

### Persistence

- `serialize`: converte `GameState` para JSON.
- `persist`: salva no localStorage.
- `load`: reidrata o estado completo.

## Regras críticas convertidas em lógica

- **Mesma seed → mesmo universo** (deterministic).
- **Sem apostas antes da rodada 4**.
- **Odds sempre entre 1.01 e 1.60**.
- **Apostas somente em vitória/empate**.
- **Bankroll zerado → reinício obrigatório**.
- **Vencedor do campeonato é irrelevante**.

## Glossário (termos necessários)

- **seed**: semente que define todo o universo.
- **deterministic**: mesmo resultado para mesma seed.
- **fixture**: tabela de jogos completa.
- **odds**: cota associada a cada aposta.
- **bankroll**: banca atual do jogador.
- **standings**: classificação do campeonato.
- **simulate**: executar uma rodada com RNG.
- **serialize**: transformar o estado em JSON.
- **persist**: salvar o estado no localStorage.
- **trend**: forma recente do time.
