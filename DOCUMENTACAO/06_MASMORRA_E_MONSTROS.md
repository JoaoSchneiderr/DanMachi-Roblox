# 06 — Masmorra e monstros

Scripts: `Labirintos.lua` (desenho dos andares), `MapGenerator.lua` (constrói), `Combate.server.lua` (monstros, IA, espólios), `AnimacaoMonstros.client.lua` (animação), `WorldInteractions.server.lua` (portais e baús), `Sobrevivencia.server.lua` (mapa explorado).

## 1. Andares ✅
Cada andar é um texto em `Labirintos.Andares[n].Mapa`. Cada caractere é um bloco de 24 × 24 studs.

| Símbolo | Significado |
|---|---|
| `#` | Parede |
| `.` | Chão |
| `E` | Chegada (portal de subida logo atrás) |
| `S` | Escada de descida (portal para o próximo andar) |
| `b` | Baú |
| `m` | Formiga Operária |
| `r` | Operária Robusta |
| `Q` | Formiga Rainha (andar 5) |
| `K` | Guardião do Labirinto (andar 15) |

| Andar | Tamanho | Operárias | Robustas | Baús | Especial |
|---|---|---|---|---|---|
| 1 | 25×25 | 11 | 2 | 3 | Feito à mão |
| 2 | 25×25 | 11 | 1 | 2 | |
| 3 | 25×25 | 8 | 5 | 1 | |
| 4 | 25×25 | 7 | 5 | 2 | |
| 5 | 29×29 | 13 | 1 | 2 | **Formiga Rainha** |
| 6 | 29×29 | 10 | 10 | 0 | |
| 7 | 29×29 | 15 | 6 | 1 | |
| 8 | 29×29 | 17 | 8 | 1 | |
| 9 | 29×29 | 13 | 3 | 0 | |
| 10 | 31×31 | 17 | 11 | 2 | |
| 11 | 31×31 | 16 | 17 | 1 | |
| 12 | 31×31 | 12 | 6 | 2 | |
| 13 | 31×31 | 13 | 15 | 2 | |
| 14 | 31×31 | 10 | 13 | 0 | |
| 15 | 29×29 | 8 | 6 | 1 | **Guardião do Labirinto**, sem descida |

- O andar 1 foi desenhado à mão; os andares 2–15 saíram de `ferramentas/gerar_labirintos.py` (dá para refazer só alguns: `--so 10-14`).
- Funções de grade: `Labirintos.Mundo` (bloco → posição), `Labirintos.Bloco` (posição → bloco), `Labirintos.Tamanho`, `Labirintos.Em` (fora do mapa = parede).
- Os marcadores `SpawnMonstro` podem ter o atributo `NivelMonstro`, que sobrescreve o nível da espécie (andares fundos têm monstros de nível maior).

## 2. Monstros ✅ (`Regras.Monstros`)

| Espécie | Raridade | Nível | Vida | Dano | Vel. | Alcance | Preparo do bote | Recarga | Visão | Escala | Catálogo |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Formiga Operária Gigante | Comum | 1 | 45 | 9 | 13 | 6 | 0,55 s | 1,4 s | 70 | 1 | 40 valis |
| Operária Robusta | Incomum | 2 | 90 | 14 | 12 | 6,5 | 0,65 s | 1,6 s | 70 | 1,3 | 80 valis |
| Formiga Rainha (chefe) | SubBoss | 6 | 900 | 26 | 11 | 9 | 0,8 s | 1,8 s | 90 | 2,2 | 400 valis |
| Guardião do Labirinto (chefe) | Boss | 18 | 2.600 | 48 | 12 | 11 | 0,9 s | 2,0 s | 110 | 2,8 | 1.200 valis |

- Dano da mordida = `Dano × (1 + 0,35 × (nível − 1)) × aleatório 0,85–1,15`. 12% de chance de ser crítico (só importa para a perda de membros).
- Todos usam o corpo de formiga montado por código (`criarFormiga`): tórax, abdômen, cabeça, mandíbulas e 6 patas com juntas Motor6D. A Rainha e o Guardião são formigas maiores, com outra cor.
- Barra de vida acima do monstro.
- **Renascimento:** 45 s depois de morrer; chefes, 5 min.

### Raridade dos monstros (`Regras.RaridadeMonstro`)

| Raridade | XP × | Pedra que deixa | Chance de espólio | Espólios garantidos |
|---|---|---|---|---|
| Comum | 1 | Lasca | 5% | 0 |
| Incomum | 2 | Pequena | 10% | 0 |
| Raro | 5 | Média | 25% | 0 |
| Elite | 10 | Grande | 50% | 0 |
| SubBoss | 30 | Pura | 100% | 1 |
| Boss | 80 | Coração de cristal | 100% | 2 |

## 3. IA dos monstros ✅ (`rodarIA`)
O estado vai para o atributo `Estado` do modelo, que o cliente usa para animar:

| Estado | Comportamento |
|---|---|
| Passeio | Sem alvo: anda até 16 studs em volta de onde nasceu |
| Perseguir | Vai atrás do alvo: em linha reta se houver visão e caminho livre (spherecast da largura do corpo); senão pelo caminho de blocos (BFS na grade) |
| Preparo | Para, vira para o alvo, fica com brilho vermelho e manda o aviso (`Efeito Aviso`) pelo tempo de preparo |
| Bote | Avança e morde, se o alvo ainda estiver no alcance e de frente |
| Atordoado | Parado (finalizador, parry, clash, magias) |
| Clash | Travado na disputa de força |
| Morto | Cai de lado, some em ~1,5 s |

- **Escolha do alvo:** continua no mesmo alvo até 1,8 × a visão. Se não tiver alvo, pega o jogador mais perto à vista dentro da visão (mostra "!").
- **Coleira:** se ficar a mais de 200 studs de onde nasceu, desiste, volta e se cura toda.
- **Destravar:** parado 1,2 s perseguindo → passo de lado e pulo.
- Só age quando há jogadores vivos no mesmo andar (senão espera 1,5 s).
- **Lentidão** (magias de gelo) reduz a velocidade por um tempo.
- **Empurrão** diminui com o tamanho (força / escala^1,5).
- Animação no cliente (`AnimacaoMonstros.client`): marcha em tripé, bote, mordida, estrelas no atordoado, tremor no clash.

## 4. Chefes 🟡
- **Formiga Rainha** (andar 5) → feito **Rainha** (necessário para sair do rank F; missão H17).
- **Guardião do Labirinto** (andar 15) → feito **Guardiao** (necessário para sair do rank D; missão H27).
- Atordoamento neles dura 45% do normal; no clash empurram ×1,45.
- Ganha o feito quem causou pelo menos 10% do dano. Aviso: "Fale com o Bram sobre a promoção".
- As arenas estão no mapa, mas a luta de chefe ainda não foi testada no Play.
- Hoje os chefes só são formigas grandes: não têm golpes especiais nem fases.

## 5. Pedras mágicas e espólios ✅
Ao morrer, todo monstro deixa **uma pedra mágica** (tipo pela raridade) e, com a chance da raridade, um **espólio** da espécie.

| Pedra | Tamanho | Preço base (nível 1) |
|---|---|---|
| Lasca | 1 | 6 valis |
| Pedra pequena | 2 | 12 |
| Pedra média | 4 | 24 |
| Pedra grande | 8 | 48 |
| Pedra pura | 20 | 120 |
| Coração de cristal | 50 | 300 |

- Preço = `6 × tamanho × (1 + 0,15 × (nível do monstro − 1))` (fórmula provisória do GDD).
- No perfil, a pedra é guardada como `"Tipo:nível"` (ex.: `"Lasca:1"`).

| Espólio | Preço | Quem deixa |
|---|---|---|
| Mandíbula de Operária | 18 | Operária, Robusta, Rainha |
| Carapaça de Operária | 30 | Robusta, Rainha, Guardião |

**Coleta:**
- Basta passar a menos de 5 studs.
- Quem causou mais dano tem **20 s de prioridade**.
- Os espólios somem em 2 min.
- **Pedras não têm limite.** Espólios têm limite **por tipo**, conforme a mochila (10 / 25 / 50). Mochila cheia: aviso uma vez.

## 6. Baús ✅ (`abrirBau`)
- Prompt no baú. Cada jogador pode abrir cada baú **uma vez a cada 15 min**.
- Primeiro sorteia um **grimório**: chance de 6% + 0,6% por andar de aprender uma magia nova (mais raras quanto mais fundo).
- Se não sair grimório, sorteia o saque:

| Peso | Saque |
|---|---|
| 45 | 1 Poção Pequena |
| 20 | 2 Rações |
| 20 | 60 valis |
| 10 | 1 Poção de Mana |
| 5 | 1 Poção Grande |

- Abrir um baú conta para as missões "Bau".

## 7. Mapa com névoa de guerra ✅
- Só aparece dentro do labirinto (minimapa no canto inferior direito; mapa grande na tecla M).
- Revela até 3 blocos pelos corredores, sem atravessar paredes.
- O cliente manda os blocos novos em lotes (`Net.Explorar`). O servidor só aceita blocos a até 4 de distância do jogador e guarda por andar em `perfil.Mapas["n"]` (texto de "0" e "1").
- Cores no mapa: dourado = subida, roxo = descida, amarelo = baú.

## 8. Bestiário ✅
- Cada espécie abatida (com 20%+ do dano) entra em `perfil.Bestiario`. Na primeira vez: aviso "Nova espécie catalogada".
- **Mirela, a Catalogadora**, paga o valor de catálogo de cada espécie nova uma única vez (`Acoes.Bestiario`). Espécies não vistas aparecem como "???".
