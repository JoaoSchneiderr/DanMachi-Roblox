# 03 — Progressão: atributos, letras, ranks e treino

Scripts: `Regras.lua` (números), `Aventura.lua` (lógica), `Comercio.server.lua` (treino e promoção), `Missoes.lua` (recompensas).

Não existe nível numérico. O personagem fica mais forte **pelo que usa na luta**, e cada atributo é mostrado como uma letra.

## 1. Os 6 atributos

| Atributo | Para que serve |
|---|---|
| Vida | Vida máxima |
| Força | Dano das armas físicas, força no clash, um pouco de vida |
| Resistência | Redução de dano, vida, menos chance de perder membros |
| Agilidade | Velocidade de corrida |
| Destreza | Chance de crítico; dano de arco e adagas |
| Magia | Mana máxima, dano de cajado e magias |

## 2. Pontos e letras
Cada atributo tem **pontos de 0 a 999** dentro do rank atual. A letra vem dos pontos:

| Letra | F | E | D | C | B | A | S |
|---|---|---|---|---|---|---|---|
| A partir de | 0 | 100 | 200 | 300 | 400 | 550 | 750 |

## 3. Valor efetivo de um atributo

```
efetivo = (talento + pontos/10 + legado) × multiplicador do rank
```

- **Talento**: atributo de criação (10 + raça + classe). Para Vida, o talento é sempre 10.
- **Legado**: o que sobrou dos ranks anteriores (ver promoção).
- **Prótese de ferro**: +2 de Resistência efetiva por membro.

| Rank | F | E | D | C | B | A | S |
|---|---|---|---|---|---|---|---|
| Multiplicador | ×1,0 | ×1,5 | ×2,2 | ×3,2 | ×4,5 | ×6,5 | ×9,0 |

## 4. Valores derivados (`Regras.Derivados`)
"mod" = soma dos modificadores % da raça e da sinergia.

| Valor | Fórmula |
|---|---|
| Vida máxima | (60 + Vida×4 + Resistência×1,5 + Força×0,5) × (1 + mod Vida) |
| Mana máxima | (20 + Magia×4) × (1 + mod Mana) |
| Velocidade | (13 + Agilidade×0,12) × (1 + mod Velocidade), no máximo 26 |
| Pulo | 7,2 × (1 + mod Pulo) |
| Redução de dano | Resistência / (Resistência + 60), no máximo 60%, + mod Defesa |
| Crítico (%) | 5 + Destreza×0,2 + mod Crítico |

Bônus de dano de um atributo: `1 + valor/50` (10 → ×1,2; 110 → ×3,2).

## 5. Treino pelo uso ✅
Durante a luta, cada ação registra **peso de uso** num atributo (`Aventura.Uso`). Só conta **dentro da masmorra** (`Andar > 0`).

| Ação | Atributo | Peso |
|---|---|---|
| Acertar golpe corpo a corpo | Força | 1,5 (finalizador 2,5) |
| Vencer um clash | Força | 3 |
| Arma rápida (cadência < 0,45) acertando | Agilidade | 0,5 |
| Crítico | Destreza | 0,5 |
| Flecha que acerta | Destreza | 1 |
| Parry | Destreza 1,5 + Resistência 0,5 | |
| Bloquear um golpe | Resistência | 1 |
| Apanhar sem bloquear | Resistência | 0,4 |
| Perder um clash | Resistência | 1 |
| Tomar dano | Vida | dano ÷ vida máx. × 10 |
| Esquivar (raça) ou rolar em combate | Agilidade | 1 / 0,5 |
| Esquiva perfeita | Agilidade | 1,5 |
| Correr | Agilidade | 0,05 por segundo |
| Disparo de cajado | Magia | 0,5 (+1 se acertar) |
| Lançar magia | Magia 0,6 + carga; outros atributos da magia 0,4 | |
| Cura do Clérigo (F) | Magia | 1 |

### XP de um abate (`morrer` no Combate + `Aventura.GanharXP`)
1. XP do monstro = `XP da espécie × XP da raridade × (1 + 0,2 × (nível − 1))`.
2. O XP é **dividido entre quem bateu**, pela fração do dano causado.
3. Multiplicado pelo mod XP da raça; família **Aurora** dá +10%.
4. **35% do XP vira Excelia** (pontos de treino livres, ver Doran).
5. Os **pontos de atributo** são repartidos pelo peso de uso da luta. Se não houve uso registrado, vão para o atributo principal da arma (Força; Destreza no arco; Magia no cajado).
6. As **maestrias** ganham 80% do XP, repartido pelo dano causado com cada estilo.
7. Se uma letra subiu, aparece o aviso "Você está mais forte!".

| Monstro | XP base por abate |
|---|---|
| Formiga Operária (nv 1) | 15 |
| Operária Robusta (nv 2) | 36 |
| Formiga Rainha (nv 6) | 2.400 |
| Guardião do Labirinto (nv 18) | 21.120 |

Para o abate contar no bestiário e nas missões, o jogador precisa ter causado **pelo menos 20% do dano**. Para ganhar o **feito** de um chefe, pelo menos 10%.

## 6. Ranks e promoção ✅
Ranks: **F → E → D → C → B → A → S**. Requisitos para subir (`Aventura.RequisitosPromocao`):
1. Soma dos pontos dos 6 atributos ≥ **2000**.
2. Pelo menos **um atributo na letra A** (550+).
3. O **feito** do rank atual:

| Sair do rank | Feito exigido |
|---|---|
| F | Derrotar a Formiga Rainha (andar 5) |
| E | Derrotar a Centopeia Titânica (andar 10) — ⚠️ **esse monstro não existe** |
| D | Derrotar o Guardião do Labirinto (andar 15) |
| C, B, A | Nenhum feito definido |

**Ao ser promovido** (balcão do Bram, ação `Promover`):
- `legado += pontos / 10` em cada atributo; os pontos voltam a 0 (as letras voltam para F);
- o rank sobe e o multiplicador aumenta;
- vida e mana enchem; o crachá e o placar mudam;
- todos os jogadores do servidor recebem o aviso.

## 7. Maestrias (técnica com um estilo de arma) ✅
12 maestrias, de 0 a 999 pontos, com letra igual aos atributos. Valem para qualquer arma do mesmo estilo.
Bônus de dano: `1 + pontos/1500` (máximo ×1,67).

| Maestria | Atributos que contam |
|---|---|
| Artes marciais | Força, Agilidade |
| Espadas | Força, Destreza |
| Armas pesadas | Força, Resistência |
| Lanças | Força, Agilidade |
| Arco e flecha | Destreza, Agilidade |
| Magia de Fogo / Luz / Raio / Gelo / Vento / Terra / Sombra | Magia |

### Técnicas (⬜ só nomes, sem efeito)
Previstas para as letras E, C, A e S de cada maestria (`Regras.Tecnicas`). A ficha (C) mostra quais estariam liberadas.

| Maestria | E | C | A | S |
|---|---|---|---|---|
| Espadas | Golpe Duplo | Corte Giratório | Lâmina do Vento | Mil Cortes |
| Armas pesadas | Pancada Atordoante | Terremoto | Quebra-Muralha | Golpe do Titã |
| Arco | Tiro Duplo | Flecha Perfurante | Chuva de Flechas | Olho do Falcão |
| Artes marciais | Rajada | Chute Giratório | Contra-ataque | Punho Celeste |
| Lanças | Estocada | Varredura | Salto Empalador | Lança Meteoro |
| Magia de Fogo | Bola de Fogo | Muralha de Chamas | Explosão | Inferno |
| Magia de Luz | Purificar | Barreira de Luz | Cura em Área | Ressurreição |
| Magia de Raio | Faísca | Corrente | Trovão | Fúria dos Céus |
| Magia de Gelo | Geada | Prisão de Gelo | Nevasca | Zero Absoluto |
| Magia de Vento | Rajada | Corte Duplo | Ciclone | Lâmina do Céu |
| Magia de Terra | Pedregulho | Muralha | Avalanche | Fúria da Terra |
| Magia de Sombra | Passo Rápido | Sombra Dupla | Abraço Sombrio | Eclipse |

## 8. Treino com o Doran (Mestre de Armas) ✅
No campo de treino da Guilda. Converte Excelia em pontos (`Acoes.Treinar`).

| Regra | Valor |
|---|---|
| Custo por sessão | 10 Excelia + 30 valis (−10% com a família Trevo) + 8 de cansaço |
| Ganho | +10 pontos no atributo escolhido |
| Limite | Só até a letra **C** (300 pontos). Daí em diante, só lutando |
| Excelia mínima | 10 |

Na mesma janela, o Doran **troca a arma** por qualquer outra permitida para a classe, de graça.

## 9. Outras fontes de progresso
- **Missões**: dão valis, itens, Excelia, XP, pontos diretos de atributo, magias, mochila e giros. Detalhes em [08_MISSOES.md](08_MISSOES.md).
  - O XP de missão vai 70% para o atributo principal da arma e 30% para Vida, mais 50% para a maestria da arma e 35% em Excelia.
- **Grimórios** nos baús e a **Mestra Arcana**: novas magias ([05_MAGIA.md](05_MAGIA.md)).
