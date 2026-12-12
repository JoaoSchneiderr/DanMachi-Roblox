# 01 — Mundo

O detalhe completo do mapa (medidas, materiais, paletas, cada andar) está em `SPEC_MAPA_AMBIENTACAO.md`. Aqui fica o resumo e o que importa para a jogabilidade.

## Premissa
- **Cidade de Lumora**: uma cidade construída em volta de um buraco. No centro fica a **Torre do Labirinto**.
- Embaixo da torre, a **masmorra** tem 15 andares. No último mora o **Guardião do Labirinto**.
- Aventureiros se registram na **Guilda**, entram em uma **Família** e descem para caçar monstros. Cada monstro morto deixa uma **pedra mágica**, que é a moeda de troca da cidade.
- A moeda é o **vali**.
- Mundo original, *inspirado* em DanMachi: nenhum personagem, nome ou lugar da obra é usado.

## Organização no espaço (eixos do Roblox)
- Y para cima. Ângulo 0 aponta para o Sul (+Z).
- **Superfície (y = 0)**: cidade centrada em (0, 0), com a torre no meio.
- **Subsolo (y = −150)**: os 15 andares lado a lado numa grade 5 × 3 (x = −1800…1800, z = 2600 / 3500 / 4400).
- **Salas de criação**: uma por jogador, escondidas no subsolo.

## Cidade de Lumora ✅
Organizada em anéis a partir do centro:

| Anel (raio em studs) | O que tem |
|---|---|
| 0–72 | Torre do Labirinto |
| até 180 | Praça central: fontes, árvores, bancos, **Altar do Destino** (roleta de raça) |
| 252 | 8 prédios principais, um por setor de 45°: Taverna, Ferraria, Oficina de Próteses, **Guilda dos Aventureiros** (com campo de treino), Alquimista, Armaduraria, Templo, Mercearia |
| 340 | Rua circular; 4 avenidas radiais com casas medievais dos dois lados |
| ~404–432 (sul) | Mercado com barracas e poço |
| ~445 (diagonais) | Sedes das 4 famílias (pátio, bandeira, boneco de treino, recrutador) |
| 540 | Muralha com 4 portões (N, S, L, O) |
| 600–1550 | Arredores: pinheiros, pedras, campos, montanhas no horizonte |

Iluminação da cidade: fim de tarde (ClockTime 16,6), névoa dourada leve, saturação um pouco baixa (tom sério).

## Torre do Labirinto ✅
- Raio 72, 13 níveis de 60 studs (6 com piso), pináculo com farol.
- **Térreo = saguão** (só a porta sul abre):
  - na entrada, **Ilian, o Guia da Torre**;
  - no fundo, 3 balcões: **Mirela** (bestiário), **Bram** (missões e promoção), **Sora** (avaliação e venda);
  - a oeste, escada colada na parede que sobe às lojas;
  - a leste, uma vala com escada que desce ao **portão da masmorra** (encostar leva ao Andar 1).
- **Andares de lojas** (2 balcões cada):

| Andar | Tema | Lojas (vendedor) |
|---|---|---|
| 1 | Acessórios | Acessórios Vento Norte (Zéfira), Joalheria Celeste (Lucien) |
| 2 | Armas raras | Arsenal Superior (Kael), Acessórios |
| 3 | Armaduras raras | Forja das Alturas (Varga), Joalheria |
| 4 | Magia | Biblioteca dos Grimórios (Mestre Aurélio), Joalheria |
| 5 | Relíquias | Antiquário das Relíquias (Velho Sallow), Arsenal |

> As lojas da torre por enquanto só **mostram o catálogo**; ainda não vendem (ver pendências).

## Masmorra (15 andares) ✅
- Cada andar é um desenho em texto em `Labirintos.lua`, com blocos de **24 × 24 studs**.
- Tudo é montado em peças do Roblox (paredes em estratos, portais, colunas, cogumelos gigantes, ruínas, poças). Só o chão é terreno, com grama 3D.
- Visual **estilizado e claro** (SmoothPlastic, pedra clara), "sol embaixo da terra": fosforescência no teto, feixes de luz, cristais e cogumelos que brilham.

### Temas por faixa de andar (`GameConfig.TemasMasmorra`)

| Andares | Tema | Clima |
|---|---|---|
| 1–4 | Galerias Superiores | Pedra bege, quente, acolhedora |
| 5–9 | Floresta Subterrânea | Pedra esverdeada, samambaias, cipós |
| 10–14 | Cavernas de Cristal | Pedra lilás, cristais roxos, mais fria |
| 15 | Covil do Guardião | Basalto, lava rachada no chão, brasas |

Ao entrar num andar, `LuzMasmorra.client` troca a luz para a do tema em 1,6 s; ao voltar à cidade, restaura a luz de fim de tarde.

### Como se anda entre os lugares
- **Cidade → masmorra**: vala no saguão da torre → portão → Andar 1.
- **Entre andares**: escada de descida (`S`) leva ao próximo andar; o portal na chegada (`E`) leva de volta ao andar anterior. Do Andar 1, o portal leva à Torre.
- **Não há atalho**: para voltar do Andar 10 à cidade é preciso subir andar por andar (ou morrer, e acordar na torre).
- Cada teleporte muda o atributo `Andar` do jogador (0 = cidade/torre). Descer de um andar para outro custa 3 de cansaço.

Detalhes de jogabilidade da masmorra (monstros, baús, chefes): [06_MASMORRA_E_MONSTROS.md](06_MASMORRA_E_MONSTROS.md).
