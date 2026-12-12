# 04 — Combate

Scripts: `Combate.server.lua` (autoridade), `Aventura.lua` (dano no jogador), `Controles.client.lua` (entrada), `CombateDinamico.client.lua` (clash e efeitos), `AnimacaoCombate.client.lua` + `AnimadorCombate.lua` (animações), `BainhaArma.lua` (sacar/guardar), `GolpesInfo.lua`.

O servidor decide tudo (dano, acertos, tempos). O cliente só pede ações e mostra efeitos.

## 1. Armas ✅ (`Regras.Armas`)

| Arma | Estilo (maestria) | Tipo | Dano | Alcance | Cone | Cadência (s) | Extra |
|---|---|---|---|---|---|---|---|
| Punhos | Artes marciais | Corpo | 5 | 6 | 70° | 0,38 | Sempre disponível |
| Espada Curta de Ferro | Espadas | Corpo | 12 | 8 | 100° | 0,55 | |
| Sabre Rubi | Espadas | Corpo | 13 | 8 | 105° | 0,55 | |
| Par de Adagas | Espadas | Corpo | 7 | 7 | 90° | 0,32 | +10% crítico |
| Maça e Escudo de Madeira | Armas pesadas | Corpo | 15 | 7,5 | 90° | 0,8 | Escudo: bloqueio segura 75% |
| Espada Larga | Espadas | Corpo | 18 | 9,5 | 120° | 0,85 | Duas mãos |
| Espada de Rocha | Espadas | Corpo | 20 | 9,5 | 120° | 0,95 | Duas mãos |
| Machado de Guerra | Armas pesadas | Corpo | 20 | 8,5 | 110° | 0,95 | Duas mãos |
| Martelo de Guerra | Armas pesadas | Corpo | 22 | 8 | 100° | 1,05 | Duas mãos |
| Lança de Arpão | Armas pesadas | Corpo | 15 | 11 | 60° | 0,7 | Duas mãos |
| Arco Curto | Arco | Distância | 10 | 160 | — | 0,7 | Flecha a 190 studs/s; duas mãos |
| Cajado de Aprendiz | Magia de Fogo | Magia | 14 | 120 | — | 0,9 | 6 de mana por disparo; orbe a 90 studs/s; queima 3/s por 3 s |
| Bastão Sagrado | Magia de Luz | Magia | 9 | 110 | — | 0,8 | 5 de mana por disparo; orbe a 110 studs/s |

- **Sem o braço esquerdo**, arco e armas de duas mãos viram Punhos (`Aventura.Arma`).
- Trocar de arma: Doran, o Mestre de Armas, de graça, dentro da lista da classe ([02_PERSONAGEM.md](02_PERSONAGEM.md)).
- Visual: cada arma tem peças em blocos geradas no Blender (`ArmasVisuais.lua`). Se existir a pasta `ReplicatedStorage.MalhasArmas`, usa as malhas 3D (ainda não importadas).

## 2. Fórmula de dano (`danoDoGolpe`)

```
dano = Dano da arma
     × (1 + média dos atributos da maestria / 50)
     × (1 + pontos da maestria / 1500)
     × (1 + mod de dano físico ou mágico + buff de dano físico)
     × penalidade de braço perdido (×0,6 sem o braço direito; ×0,85 com prótese de madeira)
     × 1,75 se crítico
     × aleatório entre 0,9 e 1,1
```

- Chance de crítico = 5% + Destreza efetiva × 0,2 + mods + extra da arma.
- **Contra-ataque**: depois de parry, esquiva perfeita ou clash vencido, o próximo golpe corpo a corpo em até 1,5 s é **crítico garantido e ×1,35**.

## 3. Ataque corpo a corpo ✅
- **Clique** (ou segurar o clique) ataca no ritmo da arma. O personagem vira para a mira do mouse.
- Acerta monstros dentro do alcance (+1,5 × escala do monstro) e do cone, com diferença de altura menor que 7. Monstros a menos de 2,5 studs sempre são atingidos.
- No máximo **3 alvos por golpe** (5 no finalizador).
- **O dano sai no clique.** A animação, o rastro do corte e o som saem no instante de impacto da animação. Atrasar o dano até o impacto é uma decisão em aberto.
- Com **cansaço abaixo de 30**, a cadência fica 25% mais lenta (vale também para a esquiva).

### Combo e finalizador
- Golpes dentro de `cadência + 0,55 s` formam uma sequência de até 3.
- O **3º golpe é o finalizador** (só armas corpo a corpo):
  - ×1,6 de dano, cone 30° mais largo e +1,5 de alcance;
  - empurra o monstro (9) e o **atordoa 0,7 s**, cancelando a mordida que vinha;
  - o golpe seguinte demora 30% a mais.
- Cada golpe do combo tem animação própria (`<Arma>_Golpe1/2/3`).

## 4. Ataque à distância ✅
- **Arco** e **cajados** disparam um projétil.
- O projétil sai no instante da soltura da animação (no máximo 0,45 s depois do clique) e só se o personagem ainda estiver vivo.
- O servidor simula o projétil com raycast contra o mapa e os monstros, até o alcance.
- No arco, a flecha aparece encaixada na corda até a soltura (`AnimacaoCombate.client`).
- Cajado e bastão gastam mana por disparo (−15% com a família Lua Prateada). Sem mana: aviso "Sem mana".

## 5. Defesa

### Bloqueio (botão direito) ✅
- Segura **60%** do dano (**75%** com escudo e os dois braços), só de golpes que vêm da frente.
- Andar bloqueando: velocidade ×0,5. Não dá para atacar bloqueando.
- Bloquear reduz pela metade a chance de perder um membro.
- Com a arma guardada, o botão direito saca primeiro; o bloqueio entra quando a arma chega na mão.

### Parry ✅
- Começar a bloquear **até 0,3 s antes** da mordida, de frente para o monstro:
  - o monstro fica atordoado 1,3 s e é empurrado;
  - abre o contra-ataque (1,5 s).
- Brilho e aviso de parry no cliente; conta para missões ("Parry").

### Rolamento (Q) ✅
- Impulso de 46 studs/s por 0,26 s na direção do movimento (ou para trás, se parado).
- **0,4 s de invulnerabilidade**, recarga de 0,9 s.
- Na masmorra, custa 1,5 de cansaço.
- Cancela a magia que estava carregando.
- Sem uma perna, não dá para rolar nem correr.

### Esquiva perfeita ✅
- Rolar **até 0,22 s antes** da mordida: nenhum dano, abre o contra-ataque.

### Esquiva da raça
- A chance de esquiva da raça (ex.: Pequenino 15%) anula qualquer golpe recebido ("Esquivou!").

## 6. Clash (disputa de força) ✅
Acontece quando um golpe corpo a corpo atinge um monstro **nos últimos 0,4 s do bote** dele.

| Regra | Valor |
|---|---|
| Duração | 3,2 s |
| Barra | Começa em 50 (vai de 0 a 100) |
| Cada ESPAÇO do jogador | +7 × (0,75 + bônus de Força × 0,25). No máximo ~16 apertos por segundo |
| Força do monstro | (17 + 2,5 × (nível − 1)) por segundo; ×1,45 se for chefe; cresce até ×1,6 no fim |
| Vitória | Barra em 100, ou ≥ 50 quando o tempo acaba |

- **Venceu:** dano ×2,6 sempre crítico; o monstro fica atordoado 1,6 s e é arremessado; abre o contra-ataque; +3 de uso de Força.
- **Perdeu:** toma a mordida ×1,6, sem poder bloquear; fica atordoado 0,9 s e é arremessado para trás.
- Durante o clash: os dois ficam parados, frente a frente. O pulo do ESPAÇO fica desligado e a câmera treme.

## 7. Corrida (Shift) ✅
- Velocidade ×1,45.
- Gasta 0,25 de cansaço por segundo, além do gasto normal.
- Não funciona bloqueando, preso (carga, clash, atordoado), sem cansaço ou sem uma perna.

## 8. Dano recebido (`Aventura.DanoNoJogador`)
Ordem de cálculo:
1. Invulnerável (rolamento) ou esquiva da raça → 0 de dano.
2. × (1 − redução), sendo redução = redução da Resistência + mod Defesa + buff Pele de Pedra, no máximo 80%.
3. × 1,25 se estiver **carregando magia**.
4. Bloqueio de frente → × 0,4 (ou × 0,25 com escudo).
5. × 1,25 se o **cansaço for 0**.
6. × (1 + mod Dano recebido).
7. Mínimo 1, arredondado.

Efeitos adicionais:
- Um golpe de **8% da vida ou mais** quebra a carga da magia ("Concentração quebrada!").
- **Perda de membro:** se o golpe for crítico do monstro (12% de chance) e a vida ficar **abaixo de 20%**, a chance é `5% × 60 / (60 + Resistência)`, metade se bloqueou. Ver [07_SOBREVIVENCIA_E_ECONOMIA.md](07_SOBREVIVENCIA_E_ECONOMIA.md).
- **Em combate:** 8 s depois do último dano dado ou recebido. Muda a regeneração e o gasto de fome e cansaço.

## 9. Atordoamento
- **Jogador atordoado:** não anda, não ataca, não rola, perde a carga da magia. Vem de perder um clash.
- **Monstro atordoado:** fica parado; o bote que vinha é cancelado. **Chefes se recuperam em 45% do tempo.**

## 10. Sacar e guardar a arma ✅
- Atributo `ArmaSacada` no personagem; o servidor manda nele. O personagem nasce com a arma guardada (se a arma tiver bainha).
- **Z** saca e guarda.
- **Clique ou bloqueio com a arma guardada** saca primeiro. Segurando o botão, o golpe ou o bloqueio sai assim que a arma chega na mão.
- Depois de **25 s sem lutar**, a arma volta sozinha para a bainha.
- A troca de lugar acontece no instante "Troca" da animação: a solda `SoldaArma` muda da mão para a parte do corpo.

| Onde a arma fica guardada | Armas |
|---|---|
| Costas, cabo sobre o ombro direito | Espada larga, machado, cajado |
| Costas | Escudo (face para fora), arco (na diagonal) |
| Cintura direita (bainha de couro) | Espada curta, maça |
| Cintura, um de cada lado | Adagas |

- Com a arma guardada não há porte nem guarda: o personagem anda com a animação padrão do Roblox.

## 11. Animações de combate ✅
73 animações feitas no Blender, tocadas direto nas juntas do R15 por cima do andar padrão (`AnimadorCombate`). Quatro camadas, de baixo para cima:

| Camada | O que toca |
|---|---|
| Porte | Como a arma é carregada (laço, só braços e tronco) |
| Guarda | Guarda de combate por 3,5 s depois de lutar, depois volta devagar ao porte |
| Estado | Laços: bloqueio, carregando magia, clash, atordoado |
| Ação | Golpes, parry, rolamento, lançar magia, impacto, sacar/guardar |

Animações por arma (`<Arma>_...`):

| Arma | Porte | Guarda | Golpes | Bloqueio | Parry | Sacar/Guardar |
|---|---|---|---|---|---|---|
| Espada, Espada Larga, Machado, Adagas, Maça, Cajado | ✅ | ✅ | 3 | ✅ | ✅ | ✅ |
| Punhos | ✅ | — | 3 | ✅ | ✅ | — |
| Arco | ✅ | — | 1 | ✅ | ✅ | ✅ |

- Genéricas: Rolamento, Magia_Carga, Magia_Lancar, Magia_LancarForte (carga ≥ 0,6), Clash, Impacto, Atordoado.
- Armas que pegam emprestado (`GolpesInfo.PREFIXO`): Bastão e Lança usam as do Cajado; Martelo usa as do Machado; Sabre Rubi usa as da Espada; Espada de Rocha usa as da Espada Larga.
- Ritmo (`GolpesInfo.VELOCIDADE`): Adagas ×1,2; Punhos ×1,15; Cajado e Arco ×1,1; Espada ×1,05; as demais ×1.
- Cada golpe tem um instante de **Impacto** exportado do Blender (rastro do corte, flecha e orbe saem nesse instante) e uma pausa de impacto (*hit-stop*) desenhada na própria animação.

## 12. Efeitos visuais (cliente)
`Net.Efeito` é disparado pelo servidor para todos. Tipos tratados:
- **Golpe:** rastro do corte e animação do combo.
- **Projetil:** flecha ou orbe visual.
- **Dano:** número flutuante (crítico maior; tremor da câmera e *hit-stop* quando é o jogador local).
- **Texto:** "!", "Esquivou!", "MEMBRO PERDIDO", "+ Lasca"...
- **Cura**, **Aviso** (o monstro vai morder), **Parry**, **EsquivaPerfeita**, **Clash**, **ClashFim**.
- **CargaInicio**, **CargaQuebrada**, **Magia** (fases: Lancar, Area, Ponto, Raio, Buff, Avanco).

Câmera: tremor, "soco" de FOV, flash de cor (`CombateDinamico.client`).
