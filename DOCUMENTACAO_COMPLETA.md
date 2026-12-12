# Documentação completa — DanMachi RPG (Roblox)

Versão de 11/12/2026. Feita lendo todo o código de `src/`, os scripts do Blender e as ferramentas do projeto.
Ela descreve **o que existe hoje**. O que ainda falta ou está quebrado fica em [14_PENDENCIAS_E_FUTURO.md](DOCUMENTACAO/14_PENDENCIAS_E_FUTURO.md).

## O jogo em uma frase
RPG de ação para Roblox, com mundo original inspirado em DanMachi. O jogador sorteia uma raça, cria o personagem e desce a masmorra de 15 andares sob a Torre do Labirinto, na Cidade de Lumora. Ele fica mais forte pelo que **usa** na luta (atributos com letras F→S), sobe de rank vencendo chefes e segue uma história em 6 capítulos.

## Mapa da documentação

| Arquivo | Assunto |
|---|---|
| [01_MUNDO.md](DOCUMENTACAO/01_MUNDO.md) | Premissa, Cidade de Lumora, Torre do Labirinto, masmorra, iluminação |
| [02_PERSONAGEM.md](DOCUMENTACAO/02_PERSONAGEM.md) | Criação de personagem, raças (gacha), classes, sinergias, aparência, códigos, Robux |
| [03_PROGRESSAO.md](DOCUMENTACAO/03_PROGRESSAO.md) | Atributos e letras, ranks, promoção, treino pelo uso, Excelia, maestrias, técnicas, treino com o Doran |
| [04_COMBATE.md](DOCUMENTACAO/04_COMBATE.md) | Armas, fórmula de dano, combo, finalizador, bloqueio, parry, esquiva, clash, sacar e guardar a arma |
| [05_MAGIA.md](DOCUMENTACAO/05_MAGIA.md) | As 16 magias, carga, mana, Dom (roleta), grimórios, Mestra Arcana, habilidade do Clérigo |
| [06_MASMORRA_E_MONSTROS.md](DOCUMENTACAO/06_MASMORRA_E_MONSTROS.md) | 15 andares, labirintos, monstros, IA, chefes, pedras, espólios, baús |
| [07_SOBREVIVENCIA_E_ECONOMIA.md](DOCUMENTACAO/07_SOBREVIVENCIA_E_ECONOMIA.md) | Fome, cansaço, regeneração, sangramento, membros e próteses, morte, itens, mochilas, lojas, famílias |
| [08_MISSOES.md](DOCUMENTACAO/08_MISSOES.md) | Sistema de missões, história (28 missões, 6 capítulos) e 32 secundárias |
| [09_NPCS_E_DIALOGO.md](DOCUMENTACAO/09_NPCS_E_DIALOGO.md) | Os 25 NPCs + recrutadores, diálogo estilo Persona, NPCs "vivos" |
| [10_INTERFACE_E_CONTROLES.md](DOCUMENTACAO/10_INTERFACE_E_CONTROLES.md) | Todas as teclas, HUD, janelas (C, B, M, J, K), balcões, rastreador, avisos |
| [11_ARQUITETURA.md](DOCUMENTACAO/11_ARQUITETURA.md) | Onde fica cada script, fluxo cliente/servidor, remotes, atributos, formato do perfil salvo |
| [12_REFERENCIA_DE_FUNCOES.md](DOCUMENTACAO/12_REFERENCIA_DE_FUNCOES.md) | Todas as funções de todos os scripts, arquivo por arquivo |
| [13_PIPELINE_E_FERRAMENTAS.md](DOCUMENTACAO/13_PIPELINE_E_FERRAMENTAS.md) | Blender (animações, armas, roupas, equipamentos), build, sincronização, testes |
| [14_PENDENCIAS_E_FUTURO.md](DOCUMENTACAO/14_PENDENCIAS_E_FUTURO.md) | Bugs conhecidos, o que não foi implementado, ideias para o futuro |

Documentos antigos que continuam valendo como detalhe:
- `README.md`: como abrir, roleta de raças, criação, malhas do Blender.
- `SPEC_MAPA_AMBIENTACAO.md`: medidas e ambientação do mapa, andar por andar.
- `PROXIMA_ETAPA.md`: histórico das últimas etapas (animações, cavernas, bainhas).
- `RELATORIO_GAMEPLAY.md` e `PLANO_SESSAO.md`: notas de sessões anteriores.

## Números do projeto

| Item | Quantidade |
|---|---|
| Scripts Lua em `src/` | 43 arquivos, ~32 mil linhas (sendo ~11,7 mil de dados gerados pelo Blender) |
| Raças sorteáveis | 13 (7 + 6 linhagens de Homem-Fera) |
| Classes | 6 |
| Armas jogáveis | 13 |
| Magias | 16, em 7 escolas |
| Maestrias | 12 |
| Animações de combate | 73 (Blender → `AnimacoesDados.lua`) |
| Espécies de monstro | 4 (2 comuns + 2 chefes) |
| Andares da masmorra | 15 |
| NPCs com perfil | 25 + 4 recrutadores de família |
| Missões | 60 (28 da história + 32 secundárias) |
| Peças no mapa assado | ~122.800 (arquivo `.rbxlx` com ~489 MB) |

## Legenda de status usada nos documentos
- ✅ feito e testado no Studio
- 🟡 feito no código, ainda não testado no jogo (ou esperando a opinião do usuário)
- ⬜ não existe ainda

## Estado do dia (11/12/2026)
- ✅ Mapa inteiro (cidade, torre, 15 andares) assado no arquivo.
- ✅ Criação de personagem, gacha de raça, combate dinâmico, magias, sobrevivência, economia básica, NPCs estilo Persona, sacar e guardar a arma.
- 🟡 **Sistema de missões novo** (história + secundárias, diário J, rastreador, missões no diálogo) e **entrar em família**: código escrito hoje, ainda **não testado no Studio**. A sincronização com o `DanMachi.rbxlx` foi interrompida no meio. Antes de testar, rode a sincronização de novo com o Studio fechado (ver [13_PIPELINE_E_FERRAMENTAS.md](DOCUMENTACAO/13_PIPELINE_E_FERRAMENTAS.md)).


---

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

Detalhes de jogabilidade da masmorra (monstros, baús, chefes): [06_MASMORRA_E_MONSTROS.md](DOCUMENTACAO/06_MASMORRA_E_MONSTROS.md).


---

# 02 — Personagem: criação, raças, classes e aparência

Scripts: `CharacterCreation.client.lua`, `RoletaUI.lua`, `PlayerData.server.lua`, `GameConfig.lua`, `RaceVisuals.lua`, `Outfits.lua`, `RostoPintado.lua`.

## 1. Fluxo da primeira entrada ✅
1. O servidor carrega o perfil do DataStore (`PlayerData.carregar`). Perfil novo = `GameConfig.NovoPerfil()`.
2. A **primeira raça é sorteada de graça** (`completarPerfil` → `SortearRaca`).
3. O personagem nasce ancorado numa **sala de criação** só dele (`posicionarNaSala`), com o atributo `NaSalaCriacao = true`.
4. O cliente abre o editor (`CharacterCreation.client`). Cada mudança vai ao servidor por `Net.AtualizarPrevia` (fila com 0,15 s entre aplicações). O cliente recolore na hora e o servidor aplica a versão oficial.
5. Ao confirmar, `Net.CreateCharacter` valida o nome, filtra pelo Roblox (`TextService`), grava classe, atributos, `Inventario = { arma inicial }`, `Criado = true` e chama `LoadCharacter` (renasce na praça).
6. Avisos de boas-vindas + kit inicial: **3 poções pequenas, 2 rações, 1 bandagem** e 150 valis.

### Regras do nome
- 3 a 16 letras.
- Só letras (com acento), espaço, hífen e apóstrofo; sem espaços duplos.
- Precisa passar pelo filtro de texto do Roblox sem mudanças.

## 2. Editor (estilo Dark Souls) ✅

| Aba | O que tem |
|---|---|
| Origem | Nome, 6 classes, atributos/vida/velocidade/mana ao vivo, roleta de raça e sinergias à esquerda |
| Corpo | Altura (dentro da faixa da raça), largura/ombros (0,85–1,15), profundidade/corpulência (0,85–1,2), cabeça (0,9–1,1), cor da pele |
| Rosto | 5 olhos (Amendoado, Redondo, Severo, Cansado, Felino), 4 sobrancelhas, 4 bocas, cor dos olhos, **marcas da raça** opcionais |
| Cabelo | Cabelos do catálogo do Roblox (busca + atalhos), tingir com a cor escolhida |
| Vestes | 6 roupas modeladas, 4 canais de cor (Principal, Secundária, Metal, Couro), botão de restaurar |

- Todo editor de cor tem paleta rápida + matiz/saturação/brilho livres.
- Câmera gira em volta do personagem (arrastar) e aproxima com a roda; nas abas de rosto e cabelo foca o rosto.
- O cabelo só é aceito se o servidor confirmar que o asset é um `HairAccessory` (`cabeloValido`, com cache).

### Roupas (`GameConfig.Roupas`)

| Id | Nome | Observação |
|---|---|---|
| Recruta | Traje de Recruta | Padrão |
| Couro | Couraça de Couro | |
| Cavaleiro | Armadura de Cavaleiro | Capa e tabardo |
| Arcanista | Manto do Arcanista | Esconde as pernas (túnica longa) |
| Sobretudo | Sobretudo Negro | Esconde as coxas |
| Clerigo | Hábito do Clérigo | Esconde as pernas |

- As cores ficam salvas em hexadecimal (`"RRGGBB"`). Canais fixos: E (couro escuro), F (ferro escuro), K (pele).
- Tudo em SmoothPlastic: o volume vem da modelagem. Peças `_B` (capa, saia, cachecol, cauda) balançam (`RoupasVivas.client`).
- O rosto é 2D, pintado na frente da cabeça (`RostoPintado`), e pisca sozinho a cada 2,5–6 s (`PiscarRostos.client`).

## 3. Raças (gacha) ✅
Sorteio por peso (`GameConfig.SortearRaca`). O jogador começa com **3 giros**; cada giro **substitui** a raça atual.
**Garantia (pity):** depois de 24 giros sem Raro ou melhor, o 25º é Raro+ garantido (`GarantiaGiros = 25`).
Tirar Épico ou Lendário anuncia para o servidor inteiro. Depois da criação, a roleta continua no **Altar do Destino**, na praça.

| Raça | Raridade | Chance real | Elemento | Bônus de atributo | Modificadores (%) | Altura |
|---|---|---|---|---|---|---|
| Humano | Comum | 33,3% | Neutro | +2 em tudo | XP +15, Dano físico +5, Cura +5, Resist. sangramento −5 | 0,95–1,08 |
| Pequenino | Comum | 19,0% | Sombra | Des +6, Agi +4, For −3 | Velocidade +15, Esquiva +15, Crítico +8, Vida −20, Dano físico −10 | 0,65–0,75 |
| Anão | Incomum | 13,3% | Terra | For +5, Res +7, Agi −3 | Vida +25, Defesa +15, Resist. sangr. +30, Velocidade −15, Pulo −25 | 0,78–0,88 |
| Amazona | Incomum | 11,4% | Trovão | For +5, Agi +4, Res +1, Mag −3 | Dano físico +15, Crítico +10, Mutilar +10, Defesa −10, Dano mágico −15 | 1,0–1,12 |
| Elfo | Raro | 6,7% | Natureza | Mag +7, Des +3, For −2, Res −2 | Dano mágico +25, Mana +20, Esquiva +5, Vida −15, Defesa −10 | 1,0–1,12 |
| Homem-Fera Cão | Incomum | 3,8% | Terra | base Fera + Res +2 | base Fera + Defesa +10, Cura +15, XP +5, Crítico −5 | 0,98–1,1 |
| Homem-Fera Lobo | Raro | 2,9% | Vento | base Fera + For +1, Res +2, Agi −1 | base Fera + Vida +10, Resist. sangr. +20, Velocidade −5 | 0,98–1,1 |
| Homem-Fera Gato | Raro | 2,9% | Vento | base Fera + Agi +2, Des +1, For −1 | base Fera + Esquiva +12, Pulo +15, Vida −10 | 0,98–1,1 |
| Homem-Fera Pantera | Raro | 1,9% | Sombra | base Fera + Agi +1, Des +2, Res −1 | base Fera + Crítico +12, Esquiva +5, Vida −10 | 0,98–1,1 |
| Homem-Fera Tigre | Épico | 1,1% | Fogo | base Fera + For +2, Des −1 | base Fera + Dano físico +10, Mutilar +12, Defesa −5 | 0,98–1,1 |
| Homem-Fera Leão | Épico | 0,8% | Luz | base Fera + For +2, Res +1, Agi −2 | base Fera + Vida +15, Dano físico +5, Velocidade −10 | 1,02–1,14 |
| Meio-Dragão | Épico | 2,4% | Fogo | For +6, Res +5, Mag +2, Agi −2 | Dano físico +20, Dano mágico +10, Defesa +15, Velocidade −5, Cura −25 | 1,05–1,18 |
| Semideus | Lendário | 0,5% | Luz | +4 em tudo | Dano físico/mágico +15, Vida +15, Velocidade +10, Crítico +10, **Dano recebido +15** | 1,02–1,12 |

- **Base Fera** (somada a toda linhagem): Agi +6, For +3, Mag −3; Velocidade +20, Pulo +20, Dano físico +10, Dano mágico −25, Mana −20.
- Chances calculadas sobre o peso total 105. (A tabela antiga do `README.md` está desatualizada.)
- Perfis antigos com a raça `"Fera"` viram a linhagem salva (ou Lobo).

### Visual de cada raça (`RaceVisuals.AplicarRaca`)
- **Humano:** cicatriz fina na bochecha (marca opcional).
- **Elfo:** orelhas pontudas.
- **Homens-Fera:** orelhas e cauda modeladas no Blender, na cor do cabelo (sem as malhas, versão em blocos).
- **Anão:** barba com argola de metal (marca opcional).
- **Amazona:** pintura de guerra na bochecha (marca opcional).
- **Meio-Dragão:** chifres e escamas na bochecha.
- **Semideus:** auréola atrás da cabeça e marcas douradas no rosto.
- **Aura do elemento:** partículas na cor do elemento (todas menos Neutro).

## 4. Classes ✅

| Classe | Bônus | Arma inicial | Magia inicial | Armas permitidas no Mestre de Armas |
|---|---|---|---|---|
| Guerreiro | For +5, Res +3 | Espada Curta de Ferro | Força do Touro | Espada Curta, Sabre Rubi, Espada Larga, Espada de Rocha, Machado, Martelo, Lança de Arpão, Punhos |
| Cavaleiro | Res +7, For +2, Agi −2 | Maça e Escudo de Madeira | Pele de Pedra | Maça e Escudo, Espada Larga, Machado, Martelo, Lança de Arpão, Punhos |
| Arqueiro | Des +6, Agi +3 | Arco Curto | Flecha Elétrica | Arco Curto, Par de Adagas, Punhos |
| Ladino | Agi +6, Des +3, Res −1 | Par de Adagas | Passo Sombrio | Par de Adagas, Espada Curta, Punhos |
| Mago | Mag +9, Res −2 | Cajado de Aprendiz | Bola de Fogo | Cajado, Punhos |
| Clérigo | Mag +5, Res +3 | Bastão Sagrado | Luz Curativa | Bastão Sagrado, Maça e Escudo, Punhos |

- Atributos iniciais = 10 em cada + bônus da raça + bônus da classe (mínimo 1). Vida começa com talento 10.
- Cada classe tem uma "Habilidade" descrita no `GameConfig` (Golpe Brutal, Muralha, Tiro Perfurante, Corte de Tendão, Lança de Fogo, Cura). **Só a do Clérigo funciona** (tecla F). Nas outras, F mostra qual técnica a maestria vai liberar.

## 5. Sinergias raça + classe ✅
Somadas aos modificadores da raça (`GameConfig.GetSinergia`). "Fera" vale para todas as linhagens.

| Raça | Classe | Nome | Efeito |
|---|---|---|---|
| Humano | Cavaleiro | Juramento de Ferro | Defesa +10, Vida +5 |
| Pequenino | Arqueiro | Olho de Águia | Crítico +12 |
| Pequenino | Ladino | Sombra Viva | Esquiva +10, Mutilar +5 |
| Anão | Cavaleiro | Bastião de Pedra | Defesa +15 |
| Anão | Guerreiro | Martelo da Montanha | Dano físico +10 |
| Amazona | Guerreiro | Fúria de Guerra | Dano físico +10, Mutilar +10 |
| Fera | Ladino | Predador | Crítico +10, Velocidade +5 |
| Elfo | Mago | Arcano Ancestral | Dano mágico +15 |
| Elfo | Arqueiro | Flecha da Floresta | Crítico +8, Dano físico +5 |
| Meio-Dragão | Guerreiro | Sangue de Dragão | Dano físico +15, Vida +10 |
| Meio-Dragão | Mago | Sopro Ancestral | Dano mágico +20 |
| Semideus | Clérigo | Mão Divina | Cura +30, Mana +20 |

### O que cada modificador faz hoje

| Modificador | Onde age |
|---|---|
| Vida, Mana, Velocidade, Pulo | `Regras.Derivados` (valores máximos) |
| Defesa | Soma na redução de dano |
| Crítico | Soma na chance de crítico |
| Dano físico / Dano mágico | Multiplica o dano de armas e magias |
| Esquiva | Chance de anular um golpe recebido |
| Dano recebido | Multiplica o dano tomado |
| Cura recebida | Poções, magia de cura |
| XP | Multiplica o XP dos abates |
| Resist. a sangramento, Chance de mutilar | ⬜ **Ainda não fazem nada** (não há sangramento graduado nem mutilação de monstros) |

## 6. Giros extras ✅
- **Códigos** (`GameConfig.Codigos`, um uso por jogador): `LUMORA` (+5), `TORRE` (+3), `MASMORRA15` (+10).
- **Robux** (Developer Products, `GameConfig.ProdutosGiros`): pacotes de 1, 10 e 30 giros. Os IDs estão como 0 (botão desativado) até o jogo ser publicado e os produtos criados. A compra passa por `ProcessReceipt`, que não entrega o mesmo recibo duas vezes.

## 7. Crachá e placar
- Acima da cabeça: nome + "Rank X Raça Classe" na cor da raridade da raça (`criarCracha`).
- `leaderstats`: **Rank** (texto) e **Valis**.


---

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
- **Missões**: dão valis, itens, Excelia, XP, pontos diretos de atributo, magias, mochila e giros. Detalhes em [08_MISSOES.md](DOCUMENTACAO/08_MISSOES.md).
  - O XP de missão vai 70% para o atributo principal da arma e 30% para Vida, mais 50% para a maestria da arma e 35% em Excelia.
- **Grimórios** nos baús e a **Mestra Arcana**: novas magias ([05_MAGIA.md](DOCUMENTACAO/05_MAGIA.md)).


---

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
- Trocar de arma: Doran, o Mestre de Armas, de graça, dentro da lista da classe ([02_PERSONAGEM.md](DOCUMENTACAO/02_PERSONAGEM.md)).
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
- **Perda de membro:** se o golpe for crítico do monstro (12% de chance) e a vida ficar **abaixo de 20%**, a chance é `5% × 60 / (60 + Resistência)`, metade se bloqueou. Ver [07_SOBREVIVENCIA_E_ECONOMIA.md](DOCUMENTACAO/07_SOBREVIVENCIA_E_ECONOMIA.md).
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


---

# 05 — Magia

Scripts: `Regras.lua` (magias), `Combate.server.lua` (`lancarMagia`, `Net.Magia`), `CombateDinamico.client.lua` (teclas, medidor de carga, visuais), `Comercio.server.lua` (aprender, Dom), `Aventura.client.lua` (grimório K, Mestra Arcana, roleta do Dom).

**Qualquer classe pode aprender qualquer magia.** Algumas exigem um tipo de arma na mão.

## 1. Como lançar ✅
- 4 espaços de magia nas teclas **R, T, G e X**.
- **Segurar** a tecla carrega; **soltar** lança.
  - Toque rápido: a magia sai assim que a carga mínima termina.
  - Segurar além da carga máxima + 2,5 s: a magia escapa sozinha.
- Enquanto carrega:
  - o personagem fica **parado**, mirando o mouse;
  - toma **+25% de dano**;
  - um golpe de 8% da vida quebra a concentração;
  - rolar (Q) cancela.
- O medidor de carga e as recargas aparecem na barra de magias do HUD.

### Carga, força e mana

```
carga (0..1) = (segundos segurados − CargaMin) / (CargaMax − CargaMin)
força       = 1 + carga × (MultMax − 1)
mana gasta  = Mana × (1 + carga × (ManaMax − 1))      (−15% na família Lua Prateada)
```

- Se a mana acabar no meio, a magia sai com a carga que a mana restante paga.
- Dano de magia: `Dano × (1 + média dos atributos da magia / 50) × (1 + maestria da escola / 1500) × (1 + mod de dano mágico) × penalidade de braço × força`, com crítico (×1,75) e variação de 0,92 a 1,08.
- **Explosões:** quem está no centro toma 100%; na borda, 60%. Explosões de área e de ponto empurram os monstros.
- Cada lançamento treina Magia (0,6 + carga), os outros atributos da magia (0,4) e a maestria da escola (4 + 8 × carga).

## 2. Escolas
Fogo, Raio, Gelo, Vento, Terra, Luz e Sombra. Cada uma treina a maestria "Magia de <escola>" e tem uma cor própria nos efeitos.

## 3. As 16 magias (`Regras.Magias`)

| Magia | Escola | Tipo | Raridade | Exige | Escala com | Dano | Mana (mín–máx) | Carga (s) | Recarga | Efeito |
|---|---|---|---|---|---|---|---|---|---|---|
| Bola de Fogo | Fogo | Projétil | Comum | — | Magia | 16 | 8–21 | 0,25–1,6 | 0,8 | Explode (raio 4→10) e queima 3/s por 3 s |
| Flecha Elétrica | Raio | Flecha | Comum | Arco | Des+Mag | 13 | 7–17 | 0,3–1,4 | 0,9 | Salta para 1→4 inimigos próximos (18 studs) |
| Lança de Gelo | Gelo | Projétil | Comum | — | Magia | 14 | 7–15 | 0,25–1,4 | 0,8 | Lentidão de 40% por 3 s (mais com carga) |
| Força do Touro | Terra | Buff | Comum | — | For+Mag | — | 10–20 | 0,4–1,8 | 4 | +20% de dano físico (× força) por 12 s (× 1 + carga) |
| Pele de Pedra | Terra | Buff | Incomum | — | Res+Mag | — | 12–24 | 0,5–2,0 | 6 | −15% de dano recebido (× força, no máx. 40%) por 10 s+ |
| Lâmina Flamejante | Fogo | Encantar | Incomum | Arma corpo a corpo | For+Mag | 5 | 12–24 | 0,5–1,8 | 5 | Por 14 s+, cada golpe causa dano extra e queima |
| Luz Curativa | Luz | Cura | Incomum | — | Magia | — | 14–30 | 0,5–2,2 | 4 | Cura 15% (× força × maestria) de todos num raio de 10→22, estanca sangramento |
| Flecha de Luz | Luz | Flecha | Incomum | Arco | Des+Mag | 15 | 9–21 | 0,35–1,6 | 1 | Atravessa todos os inimigos da linha |
| Lâmina do Vento | Vento | Projétil | Raro | Arma corpo a corpo | For+Mag | 18 | 10–24 | 0,3–1,5 | 1,2 | Corte largo (6→12) que atravessa inimigos, alcance 70 |
| Relâmpago | Raio | Raio | Raro | — | Magia | 22 | 14–33 | 0,5–2,0 | 2 | Cai onde mira (raio 5→10) e atordoa 0,5→1,4 s |
| Nova de Gelo | Gelo | Área | Raro | — | Magia | 15 | 16–35 | 0,6–2,0 | 3 | Explosão em volta (9→18) com lentidão de 50% |
| Passo Sombrio | Sombra | Avanço | Raro | — | Agi+Mag | 14 | 10–20 | 0,2–1,2 | 2,5 | Teleporta 14→30 studs à frente, cortando quem estava no caminho; 0,35 s invulnerável |
| Terremoto | Terra | Área | Épico | — | For+Mag | 24 | 20–44 | 0,8–2,4 | 6 | Racha o chão (10→20) e atordoa 0,8→2 s |
| Explosão | Fogo | Ponto | Épico | — | Magia | 34 | 24–57 | 1,0–3,0 | 5 | Explosão enorme onde mira (8→18), queima 5/s |
| Tempestade | Raio | Raio | Lendário | — | Magia | 20 | 30–66 | 1,2–3,2 | 10 | 4→10 raios espalhados (16 studs) na área mirada |
| Julgamento Solar | Luz | Ponto | Lendário | — | Magia | 46 | 32–70 | 1,5–3,5 | 12 | Coluna de luz que cai do teto (7→14) |

Os pares "a→b" vão do valor sem carga ao valor com carga máxima.

### Tipos de magia
- **Projétil / Flecha:** voa na direção da mira. Flecha exige arco; Perfura atravessa; Saltos pula para monstros próximos.
- **Área:** explode em volta do jogador.
- **Ponto / Raio:** cai no ponto mirado (até o alcance), com 0,6 s (ponto) ou 0,35 s (raio) de aviso.
- **Buff:** efeito no próprio jogador por um tempo.
- **Encantar:** dá efeito à arma corpo a corpo.
- **Cura:** cura todos os jogadores no raio.
- **Avanço:** teleporte curto que corta no caminho.

## 4. Como conseguir magias
1. **Magia da classe** (já começa sabendo):

| Classe | Magia inicial |
|---|---|
| Guerreiro | Força do Touro |
| Cavaleiro | Pele de Pedra |
| Arqueiro | Flecha Elétrica |
| Ladino | Passo Sombrio |
| Mago | Bola de Fogo |
| Clérigo | Luz Curativa |

2. **Dom** (roleta, ver abaixo).
3. **Ysolde, a Mestra Arcana** (campo de treino da Guilda). Ela ensina se o melhor atributo da magia tiver a letra mínima:

| Raridade | Letra mínima | Preço |
|---|---|---|
| Comum | F | 150 |
| Incomum | E | 400 |
| Raro | D | 1.200 |
| Épico | C | 3.500 |
| Lendário | — | Não ensina ("só o destino concede") |

4. **Grimórios nos baús:** chance de 6% + 0,6% por andar de achar uma magia que o jogador ainda não tem. Quanto mais fundo, mais raras (inclusive lendárias).
5. **Missões:** H21 dá a Lança de Gelo. Magia já conhecida vira +30 de Excelia.

Magia nova vai para o primeiro espaço livre. O **grimório (K)** troca o que fica em cada tecla.

## 5. Roleta do Dom ✅
Todo aventureiro tem um **Dom**: uma magia sorteada que carrega desde o começo.

| Regra | Valor |
|---|---|
| Giros iniciais | 3 (missões H17 e H28 dão +1 cada) |
| Pesos | Comum 50, Incomum 28, Raro 15, Épico 5,5, Lendário 1,5 |
| Garantia | Depois de 11 giros sem Raro, o 12º é Raro ou melhor |
| Filtro | Só magias que o jogador não conhece e que a arma atual permite |

- O último giro fica valendo. O jogador pode "Ficar com este Dom" antes de acabar os giros.
- Depois de aceito, o Dom vai para o grimório e não muda mais.
- A janela do Dom abre sozinha na primeira vez que o jogador está na cidade sem Dom. Enquanto não houver Dom, a tecla **K** abre a roleta em vez do grimório (`renderDom`).

## 6. Habilidade do Clérigo (F) ✅
- 18 de mana (−15% Lua Prateada), recarga de 8 s.
- Cura **25% da vida** de todos os jogadores num raio de 18 studs e estanca o sangramento.
- Treina Magia e a maestria Magia de Luz.
- Nas outras classes, F mostra qual técnica a maestria vai liberar (técnicas ainda não existem).


---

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


---

# 07 — Sobrevivência e economia

Scripts: `Sobrevivencia.server.lua` (relógio de desgaste e morte), `Aventura.lua` (membros, mochila, valis), `Combate.server.lua` (barra de itens), `Comercio.server.lua` (lojas e balcões), `Regras.lua` (números).

## 1. Barras de sobrevivência ✅
O servidor atualiza tudo **uma vez por segundo** (`tick`). Fome e cansaço vão de 0 a 100 e ficam salvos no perfil.

| Regra | Valor |
|---|---|
| Fome na masmorra | 100 → 0 em ~40 min (×1,5 em combate) |
| Cansaço em combate | 100 → 0 em ~30 min |
| Cansaço fora de combate (na masmorra) | 100 → 0 em ~2 h |
| Correr | +0,25 de cansaço por segundo |
| Rolar | 1,5 de cansaço |
| Descer um andar | 3 de cansaço |
| Sessão de treino com o Doran | 8 de cansaço |
| **Na cidade** | Fome e cansaço **não caem** |

| Estado | Limite | Efeito |
|---|---|---|
| Com fome | Fome < 30 | A vida para de regenerar na masmorra |
| Faminto | Fome = 0 | Perde 0,4% da vida por segundo |
| Cansado | Cansaço < 30 | Ataques e rolamentos 25% mais lentos |
| Exausto | Cansaço = 0 | Não corre e toma +25% de dano |

### Regeneração
- A regeneração padrão do Roblox é removida: a vida só volta pelas regras abaixo.

| Onde | Vida | Mana |
|---|---|---|
| Masmorra | 0,5% a cada 10 s, só fora de combate e com fome ≥ 30 | 1% a cada 2 s |
| Cidade | 0,2% por segundo | 3% por segundo |

## 2. Perda de membros e sangramento ✅
- Só acontece com a **vida abaixo de 20%**, num **golpe crítico** do monstro (12% dos golpes).
- Chance: `5% × 60 / (60 + Resistência efetiva)`; metade se o jogador bloqueou.
- Perde um membro natural ao acaso: braço direito, braço esquerdo, perna direita ou perna esquerda.
- O membro some do corpo (e a roupa presa nele). Aparece "MEMBRO PERDIDO" e o aviso.
- **Sangramento:** 1% da vida por segundo até usar bandagem, poção, magia de cura ou a cura do Clérigo.

| Membro perdido | Efeito |
|---|---|
| Braço direito | Dano ×0,6 |
| Braço esquerdo | Não usa arco, escudo nem armas de duas mãos (vira Punhos) |
| Qualquer perna | Movimento ×0,6, pulo pela metade, não corre nem rola |

### Próteses (Oficina de Próteses, Otto) ✅

| Prótese | Preço | Função devolvida | Extra |
|---|---|---|---|
| Madeira | 250 valis | 85% | — |
| Ferro | 1.200 valis | 100% | +2 de Resistência efetiva |

- A prótese troca a cor e o material do membro no corpo; a arma continua na mão da prótese.
- A janela da oficina só mostra próteses para membros que o jogador perdeu.
- Existe outra lista de próteses mecânicas em `GameConfig.Proteses` (braço mecânico, braço-garra, perna de pau, perna de mola), mas ela **não é usada** pelo jogo hoje.

## 3. Morte ✅
- **Na cidade:** renasce normalmente, sem perdas.
- **Na masmorra** (`aoMorrer`):
  - perde **todas as pedras mágicas** e **todos os espólios** da mochila;
  - fome e cansaço voltam a pelo menos 50;
  - renasce no saguão da Torre ("Alguém te arrastou até a Torre...");
  - missões marcadas "volte com vida" (`ResetaAoMorrer`) zeram o progresso.
- Valis, consumíveis, atributos e membros perdidos continuam como estavam.

## 4. Consumíveis e barra de itens ✅
A barra fica embaixo, no centro, com **5 espaços** (+2 com a mochila de expedição). Os consumíveis entram sozinhos, na ordem padrão. Teclas **1–7** ou clique.

| Item | Preço | Efeito | Observação |
|---|---|---|---|
| Poção Pequena | 25 | Cura 30% da vida | Poção |
| Poção Média | 90 | Cura 60% | Só a partir do rank E |
| Poção Grande | 300 | Cura 100% | Rara em baús; não está à venda |
| Poção de Mana | 40 | Recupera 50% da mana | Poção |
| Ração de Viagem | 15 | Fome +35 | |
| Bandagem | 20 | Cura 8% e estanca o sangramento | |

- **Poções** dividem uma recarga de **6 s** (sombra escura no espaço da barra).
- Toda poção também estanca o sangramento.
- Cura recebida da raça vale para poções.

## 5. Mochilas ✅

| Mochila | Limite por tipo de espólio | Preço | Extra |
|---|---|---|---|
| Couro | 10 | Inicial | — |
| Viajante | 25 | 600 | Recompensa da missão H18 |
| Expedição | 50 | 2.500 | +2 espaços na barra de itens |

Pedras mágicas não têm limite. Comprar mochila igual ou pior não é permitido.

## 6. Valis e onde gastar ✅
Começa com **150 valis**. O placar mostra o total.

### Lojas que vendem de verdade (`Regras.LojasVendem`)

| Loja (vendedor) | O que vende |
|---|---|
| Alquimia Frasco Azul (Nym) | Poção Pequena, Poção Média, Poção de Mana |
| Mercearia Pão & Faca (Tomé) | Ração, Bandagem, Mochila de Viajante, Mochila de Expedição |
| Taverna do Javali Bêbado (Rosa) | Ensopado quente (12 valis, fome cheia), Quarto por uma noite (40 valis, vida, mana e cansaço cheios) |
| Oficina de Próteses (Otto) | Próteses de madeira e ferro |

### Lojas que só mostram o catálogo ⬜
Ferraria (Hagan), Armaduraria (Brida), Templo (Irmã Celene) e as 6 lojas da Torre (Joalheria, Arsenal, Forja das Alturas, Biblioteca, Antiquário, Acessórios). A janela lista os itens com preço e o aviso "chegam numa próxima atualização".

### Balcões do saguão da Torre ✅

| Balcão | O que faz |
|---|---|
| Sora, a Avaliadora | Mostra o valor de cada pedra e espólio; **"Vender tudo"** troca a mochila inteira por valis |
| Mirela, a Catalogadora | Paga o valor de catálogo de cada espécie nova do bestiário |
| Bram, o Mestre de Missões | Contratos (missões repetíveis) e **promoção de rank** |

### Campo de treino da Guilda ✅

| NPC | O que faz |
|---|---|
| Doran, o Mestre de Armas | Treina atributos com Excelia (30 valis por sessão) e troca a arma |
| Ysolde, a Mestra Arcana | Ensina magias (150 a 3.500 valis) |

Regras de todos os balcões:
- Não funcionam dentro da masmorra.
- No máximo 4 ações por segundo.
- A janela fecha se o jogador se afastar mais de 20 studs.

## 7. Famílias 🟡 (entrar = implementado hoje, não testado)
Quatro sedes nas diagonais da cidade. No diálogo com o recrutador há a opção **"Entrar na família"** (`Acoes.EntrarFamilia`).
- A primeira entrada é grátis. **Trocar de família custa 300 valis.**
- O jogador fica com o atributo `Familia` e conta para a missão H03.

| Família | Foco | Benefício | Funciona? |
|---|---|---|---|
| Aurora | Exploração | +10% de XP | ✅ (vale em todos os abates) |
| Ferro Rubro | Combate e chefes | +8% de dano contra chefes | ⬜ não implementado |
| Lua Prateada | Magia e pesquisa | −15% no custo de mana | ✅ (magias, cajados e cura do Clérigo) |
| Trevo | Comércio e cura | −10% nos preços das lojas e próteses | ✅ (todas as compras, treino e magias da Mestra) |

## 8. Fontes de dinheiro (resumo)
1. Vender pedras e espólios à Sora.
2. Catalogar espécies novas com a Mirela.
3. Baús (60 valis em 20% dos saques).
4. Recompensas de missões (de 30 a 2.000 valis).


---

# 08 — Missões 🟡

Código escrito em 11/12/2026; **ainda não testado no Studio**.

Scripts:
- `ReplicatedStorage/MissoesDados.lua`: todas as missões e as funções de leitura, usadas pelo servidor e pelo cliente.
- `ServerStorage/Missoes.lua`: o motor (aceitar, progresso, entregar, recompensas).
- `ServerScriptService/Missoes.server.lua`: liga o motor aos eventos e ao remote `Net.Missao`.
- `StarterPlayerScripts/Missoes.client.lua`: o rastreador na tela.
- `DialogoNPC.client.lua`: o botão "Missão" na conversa.
- `Aventura.client.lua`: o diário (J) e o quadro do Bram.

O sistema antigo (uma missão por vez, só no Bram) foi substituído. Uma missão antiga salva no perfil vira uma missão ativa do sistema novo.

## 1. Como funciona

### Categorias

| Categoria | Cor | Quem oferece |
|---|---|---|
| História | Dourado | Linha principal, uma de cada vez, em ordem |
| Treinamento | Azul | Doran, Ysolde, Hector |
| Contrato da Guilda | Laranja | Bram (repetíveis) |
| Encomenda | Verde | Comerciantes da cidade |
| Exploração | Lilás | Guia, Antiquário, Mirela, Bibliotecário |
| Pedido da cidade | Rosa | Moradores |

### Regras
- **História:** só a próxima missão da lista fica disponível. Ela não pode ser abandonada nem conta no limite de secundárias.
  - Quando a próxima missão não tem NPC (H01 e H27), ela começa sozinha.
- **Secundárias:** no máximo **5 ativas** ao mesmo tempo. Podem ser abandonadas.
- **Requisitos (`Requer`):** um rank mínimo, uma missão concluída, ou uma etapa da história concluída.
- **Repetíveis:** podem ser feitas de novo; algumas têm recarga (ex.: 2 h, 4 h, 20 h).
- **Sequencial:** os objetivos contam um de cada vez, na ordem.
- **ResetaAoMorrer:** morrer **dentro da masmorra** zera o progresso ("Missão falhou").
- **AutoEntrega:** entrega sozinha ao cumprir.
- **Aceitar e entregar** exigem estar a até 24 studs do NPC certo. Abandonar e rastrear funcionam em qualquer lugar.

### Tipos de objetivo e o que os conta

| Objetivo | Conta quando | Quem dispara o evento |
|---|---|---|
| Falar {Npc} | Abrir a conversa com o NPC | `WorldInteractions` (prompt "Falar") |
| Abater {Espécie?, AndarMin?, AndarMax?} | Matar um monstro (com 20%+ do dano) | `Aventura.RegistrarAbate` |
| Andar {Andar} | Chegar a esse andar ou mais fundo | Portal (`WorldInteractions`) |
| Retornar | Voltar à superfície pelo portal (Andar 1 → Torre) | Portal |
| Feito {Id} | Ganhar o feito do chefe | `Combate.morrer` + revisão do perfil |
| Rank {Rank} | Estar no rank ou acima | Revisão do perfil |
| Familia | Fazer parte de uma família | Revisão do perfil |
| Vender | Usar "Vender tudo" na Sora | `Comercio` |
| Catalogar | Registrar espécies com a Mirela (conta cada espécie) | `Comercio` |
| Treinar | Fazer uma sessão com o Doran | `Comercio` |
| Comprar {Item?} | Comprar qualquer coisa (ou o item indicado) | `Comercio` |
| Bau {AndarMin?} | Abrir um baú cheio | `WorldInteractions.abrirBau` |
| Pedra {TipoPedra?, AndarMin?} | Pegar pedras mágicas | `Aventura.AdicionarPedra` |
| Bloqueio, Parry, EsquivaPerfeita, Finalizador, Clash | Fazer a ação no combate (clash = vencer) | `Aventura.DanoNoJogador` e `Combate` |
| Magia {CargaMin?} | Lançar magia (com carga mínima de 0 a 1) | `Combate.lancarMagia` |
| AprenderMagia | Aprender com a Ysolde | `Comercio` |
| Entregar {Drop / Item / Pedra} | Ter na mochila; é **consumido** ao entregar (pedras: as de nível mais baixo primeiro) | Lido da mochila |

### Recompensas (`Missoes.Recompensar`)

| Campo | Efeito |
|---|---|
| Valis | Somados |
| Itens | Consumíveis somados |
| Excelia | Somada |
| XP | 70% no atributo principal da arma, 30% em Vida, 50% na maestria da arma, 35% em Excelia |
| Atributos | Pontos diretos (até 999), com aviso se a letra subir |
| Magia | Aprende e equipa num espaço livre; se já conhecia, +30 Excelia |
| Mochila | Só troca se for melhor; senão paga metade do preço em valis |
| Giros / GirosDom | Giros de raça / giros da roleta do Dom |

Avisos: "Objetivo cumprido", "Missão cumprida: fale com X", "Missão concluída" com o prêmio, e o nome do capítulo novo quando a história avança.

### Onde o jogador vê as missões
- **Conversa com o NPC:** aparece "Missão", "Missão (nova)" ou "Missão (entregar)". O submenu lista as missões para entregar, as novas e as em andamento (no máximo 5 + Voltar).
  - Nova: mostra as falas, os objetivos e a recompensa → "Aceitar" ou "Agora não".
  - Entregar: mostra as falas de entrega e o prêmio.
- **Diário (J):** a história (capítulo, objetivos, recompensa), as secundárias ativas (com "Abandonar" e "Seguir na tela"), quem tem missão disponível e o total de concluídas.
- **Rastreador** (lado direito da tela): a missão da história sempre aparece; a secundária "seguida" também; e um aviso de quantas estão prontas para entregar. Pisca quando o progresso muda e some durante as conversas.
- **Quadro do Bram:** seus contratos (com Entregar/Abandonar) e o quadro de contratos disponíveis.

## 2. História (28 missões, 6 capítulos)

### Prólogo — Um nome no registro

| Id | Nome | Quem dá → quem recebe | Objetivos | Recompensa |
|---|---|---|---|---|
| H01 | Chegada a Lumora | (sozinha) → Ilian | Falar com o Guia da Torre | 50 valis |
| H02 | O registro da Guilda | Ilian → Nádia | Falar com a Recepcionista | 30 valis, 2 Poções Pequenas |
| H03 | Uma família para chamar de lar | Nádia | Entrar numa família | 100 valis, 10 Excelia |
| H04 | Mochila pronta | Nádia → Gerald | Comprar algo; falar com Gerald | 2 Rações, 1 Bandagem |

### Capítulo 1 — A primeira descida

| Id | Nome | Quem dá → quem recebe | Objetivos | Recompensa |
|---|---|---|---|---|
| H05 | O portão da masmorra | Gerald | Andar 1; 5 Operárias; voltar (reseta ao morrer) | 80 valis, 40 XP, Vida +10 |
| H06 | O preço das pedras | Gerald → Sora | Vender na Sora | 40 valis |
| H07 | Registro do bestiário | Sora → Mirela | Catalogar 1 espécie | 60 valis, 15 Excelia |
| H08 | Suor no pátio | Mirela → Doran | 1 sessão de treino | 20 Excelia, Vida +10, Força +10 |
| H09 | Trabalho de verdade | Doran → Bram | Falar com o Bram | 50 valis |

### Capítulo 2 — As galerias superiores

| Id | Nome | Quem dá → quem recebe | Objetivos | Recompensa |
|---|---|---|---|---|
| H10 | Descida controlada | Bram | Andar 3; voltar (reseta) | 120 valis, 60 XP, 1 Poção de Mana |
| H11 | Casca grossa | Bram | 3 Robustas | 100 valis, Resistência +20 |
| H12 | Becos e baús | Bram | Abrir 2 baús | 80 valis, 15 Excelia |
| H13 | A maré das formigas | Bram → Gerald | Falar com Gerald | 30 XP |
| H14 | Ecos do quinto andar | Gerald | Andar 5; voltar (reseta) | 150 valis, 80 XP, 1 Poção Grande |

### Capítulo 3 — A Rainha das Galerias

| Id | Nome | Quem dá → quem recebe | Objetivos | Recompensa |
|---|---|---|---|---|
| H15 | Diminuir a ninhada | Gerald | 15 monstros do andar 4 para baixo | 150 valis, 100 XP |
| H16 | Bênção da Chama Branca | Gerald → Irmã Celene | Entregar 2 Bandagens | Vida +20, 1 Poção Grande |
| H17 | Regicídio | Celene → Gerald | Feito: Rainha | 500 valis, 200 XP, 1 giro do Dom |
| H18 | Ascensão | Gerald → Bram | Chegar ao rank E | 300 valis, Mochila de Viajante |

### Capítulo 4 — A floresta sob a pedra

| Id | Nome | Quem dá → quem recebe | Objetivos | Recompensa |
|---|---|---|---|---|
| H19 | Verde sob a pedra | Bram (exige rank E) | Andar 6; 10 monstros do andar 6+ | 250 valis, 120 XP |
| H20 | Amostras para a Mirela | Bram → Mirela | Entregar 3 Carapaças | 200 valis, 40 Excelia |
| H21 | Pedras que cantam | Mirela → Ysolde | Falar com Ysolde; 5 pedras do andar 8+ | 200 valis, Magia +30, **Lança de Gelo** |
| H22 | Rumo às cavernas de cristal | Ysolde | Andar 10; voltar (reseta) | 300 valis, 150 XP, 2 Poções Grandes |

### Capítulo 5 — A febre de cristal

| Id | Nome | Quem dá → quem recebe | Objetivos | Recompensa |
|---|---|---|---|---|
| H23 | Febre de cristal | Ysolde | 20 monstros do andar 10+ | 400 valis, 200 XP |
| H24 | O emblema perdido | Ysolde → Gerald | Falar com Gerald; Andar 14; 1 baú do andar 12+ | 300 valis, 200 XP, Força +20, Destreza +20 |
| H25 | Forja para o fim | Gerald → Hagan | Entregar 10 Mandíbulas | Força +30, 2 Poções Grandes |

### Capítulo 6 — O covil do Guardião

| Id | Nome | Quem dá → quem recebe | Objetivos | Recompensa |
|---|---|---|---|---|
| H26 | Diante do covil | Hagan (entrega sozinha) | Andar 15 | 100 XP |
| H27 | O Guardião do Labirinto | (sozinha) → Gerald | Feito: Guardião | 1.000 valis, 400 XP |
| H28 | Lenda de Lumora | Gerald → Bram | Falar com Nádia; falar com Bram | 2.000 valis, 400 XP, 3 giros de raça, 1 giro do Dom |

**Enredo:**
- Gerald, o veterano, perdeu seu grupo, a **Raposa de Prata**, no fundo da masmorra há 20 anos.
- A ninhada de formigas está subindo porque algo no fundo alimenta a masmorra inteira.
- As pedras dos andares fundos "cantam" no mesmo ritmo, como um coração. Os monstros das cavernas de cristal estão com **febre de cristal**.
- No andar 14, o jogador acha o emblema da Raposa de Prata.
- O coração de cristal do Guardião é a fonte. Derrotá-lo silencia as pedras e transforma o jogador em lenda de Lumora.

## 3. Secundárias (32)

### Treinamento

| Id | Nome | NPC | Requer | Objetivo | Recompensa |
|---|---|---|---|---|---|
| T01 | Postura de guarda | Doran | H08 | 10 bloqueios | Resistência +25, 10 Excelia |
| T02 | Aparar no tempo certo | Doran | T01 | 3 parries | Destreza +25, 15 Excelia |
| T03 | Dança da esquiva | Doran | H08 | 3 esquivas perfeitas | Agilidade +25, 15 Excelia |
| T04 | Golpe final | Doran | H08 | 10 finalizadores | Força +25, 20 XP |
| T05 | Queda de braço | Doran | T04 | Vencer 2 clashes | Força +30, 20 Excelia |
| T06 | Primeiras faíscas | Ysolde | H08 | Lançar 10 magias | Magia +25, 1 Poção de Mana |
| T07 | Carga total | Ysolde | T06 | 3 magias com carga máxima | Magia +30, 2 Poções de Mana |
| T08 | Disciplina diária | Doran | H08 | 3 sessões de treino (repetível, 20 h) | 20 Excelia, 60 valis |
| T09 | Um grimório novo | Ysolde | T06 | Aprender 1 magia | 150 valis, 2 Poções de Mana |
| T10 | Sentinela do portão | Hector | H05 | 25 monstros | Vida +30, 120 valis |

### Contratos da Guilda (Bram, todos repetíveis)

| Id | Nome | Requer | Objetivo | Recompensa |
|---|---|---|---|---|
| PragaGalerias | Praga nas galerias | H09 | 10 Operárias no andar 1 | 150 valis, 2 Poções Pequenas |
| Robustas | Carapaças duras | H09 | 3 Robustas | 220 valis, 1 Poção de Mana |
| C03 | Limpeza do terceiro andar | H10 | 15 monstros no andar 3 | 200 valis, 40 XP |
| C04 | Ninhos da floresta | Rank E | 20 monstros nos andares 6–9 | 450 valis, 80 XP |
| C05 | Patrulha de cristal | H22 | 25 monstros do andar 10+ | 900 valis, 150 XP |
| C06 | A Rainha voltou | H17 | Matar a Rainha (recarga 2 h) | 600 valis, 120 XP, 1 Poção Grande |
| C07 | Coleta de pedras | H09 | 12 pedras mágicas | 120 valis, 10 Excelia |

### Encomendas

| Id | Nome | NPC | Requer | Objetivo | Recompensa |
|---|---|---|---|---|---|
| S01 | Mandíbulas para o Hagan | Hagan | H06 | Entregar 5 Mandíbulas | 150 valis, Força +10 |
| S02 | Couraça da Velha Brida | Brida | H11 | Entregar 4 Carapaças | 220 valis, Resistência +15 |
| S03 | Pó de pedra para o Nym | Nym | H06 | Entregar 5 Lascas | 3 Poções Pequenas, 2 de Mana |
| S04 | Molas para o Otto | Otto | H11 | Entregar 2 Carapaças | 180 valis, 10 Excelia |
| S05 | A ferramenta do Pip | Pip | H05 | Abrir 1 baú | 60 valis, 2 Bandagens |
| S06 | Brilho celeste | Lucien | H14 | Entregar 3 Pedras Pequenas | 250 valis |

### Exploração

| Id | Nome | NPC | Requer | Objetivo | Recompensa |
|---|---|---|---|---|---|
| E01 | Cartógrafo iniciante | Ilian | H05 | Chegar ao andar 4 | 100 valis, 30 XP |
| E02 | Caçador de tesouros | Sallow | H12 | Abrir 5 baús | 300 valis, 30 Excelia |
| E03 | Bestiário vivo | Mirela | H07 | Catalogar 2 espécies | 200 valis, 20 Excelia |
| E04 | Livros perdidos | Aurélio | H14 | 3 baús do andar 5+ | 40 Excelia, Magia +20 |

### Pedidos da cidade

| Id | Nome | NPC | Requer | Objetivo | Recompensa |
|---|---|---|---|---|---|
| D01 | Ervas sumidas | Lia | H02 | Falar com Tomé, Nym e Lia (em ordem) | 40 valis, 2 Poções Pequenas |
| D02 | Canção para a taverna | Rosa | H02 | Falar com Fino; comprar o Ensopado | 60 valis, 3 Rações |
| D03 | Pão para os que esperam | Irmã Celene | H03 | Entregar 3 Rações | Vida +15, 2 Bandagens |
| D04 | Relatório para a Guilda | Nádia | H06 | Vender 3 vezes (repetível, 4 h) | 100 valis, 10 Excelia |
| D05 | Rumores do Gerald | Fino | H13 | Falar com Gerald; falar com Fino | 80 valis, 15 Excelia |

## 4. Funções de dados (`MissoesDados`)

| Função | O que faz |
|---|---|
| `Get(id)` / `PorId` | Busca a missão |
| `Historia` | Lista da história em ordem (cada missão ganha `Ordem`) |
| `EntregaDe(m)` | Com quem se entrega (`Entrega` ou `Npc`; nil se AutoEntrega) |
| `ProximaHistoria(concluidas)` | Primeira missão da história ainda não concluída |
| `CapituloDe(id)` | Dados do capítulo |
| `RequisitosOk(m, ctx)` | Rank, missão e história exigidos (devolve o motivo) |
| `Disponivel(m, ctx)` | Requisitos + não ativa + não concluída (ou repetível fora da recarga) + é a próxima da história |
| `TempoTexto(seg)` | "2 h 15 min" |
| `NomeNpc(id)` / `NpcComTitulo(id)` | Nome do NPC a partir de `NPCPerfis` |
| `TextoObjetivo(o)` | Texto do objetivo ("Derrote 5 Formigas Operárias no Andar 1") |
| `QtdNaMochila(o, inv)` | Quanto do item de "Entregar" o jogador tem |
| `ProgressoObjetivo(o, registrado, inv)` | (atual, total) de um objetivo |
| `Cumprida(m, ativa, inv)` | Todos os objetivos cumpridos? |
| `ObjetivoAtual(m, ativa, inv)` | Índice do primeiro objetivo que falta |
| `TextoRecompensa(r)` | "120 valis • 60 XP • 1x Poção de Mana" |
| `DoNpc(npc, ctx, inv)` | Para o diálogo: (prontas para entregar, novas, em andamento) |

Funções do motor no servidor: [12_REFERENCIA_DE_FUNCOES.md](DOCUMENTACAO/12_REFERENCIA_DE_FUNCOES.md) (seção `Missoes.lua`).


---

# 09 — NPCs e diálogo

Scripts: `NPCPerfis.lua` (quem é cada NPC), `NPCModelos.lua` (monta o modelo), `DialogoNPC.client.lua` (conversa), `NPCsVivos.client.lua` (animação), `WorldInteractions.server.lua` (prompts), `GameConfig.NPCs` (falas antigas e textos de balcão).

## 1. Os NPCs ✅

| Id do perfil | Nome | Função | Onde fica | Na mão | Botão de compra/serviço | Missões que oferece |
|---|---|---|---|---|---|---|
| Veterano | Gerald | Veterano da masmorra, mentor da história | Praça, perto da Torre | Bengala (perna de pau) | — | H05, H06, H14, H15, H16, H18, H25, H28 |
| Guarda | Hector | Guarda do Portão Sul | Portão Sul da muralha | Lança e escudo | — | T10 |
| Recepcionista | Nádia | Recepcionista da Guilda | Guilda dos Aventureiros | Prancheta e pena | — | H03, H04, D04 |
| Mercadora | Lia | Vende frutas no mercado | Mercado (sul) | Cesta | — | D01 |
| GuiaTorre | Ilian | Guia da Torre | Entrada do saguão | Cajado-lanterna | — | H02, E01 |
| Treinador | Doran | Mestre de Armas | Campo de treino da Guilda | Espada de treino | Treinar | H09, T01–T05, T08 |
| MestraArcana | Ysolde | Mestra Arcana | Campo de treino da Guilda | Orbe | Aprender magias | H22, H23, H24, T06, T07, T09 |
| Otto | Otto | Mecânico de Próteses (tem prótese) | Oficina de Próteses | Chave | Comprar (próteses) | S04 |
| Aprendiz | Pip | Aprendiz da oficina | Oficina de Próteses | Engrenagem | — | S05 |
| Bardo | Fino | Bardo | Frente da Taverna | Alaúde nas costas | — | D05 |
| Catalogadora | Mirela | Catalogadora do Bestiário | Saguão da Torre | Lupa | Bestiário | H08, H21, E03 |
| MestreMissoes | Bram | Mestre de Missões | Saguão da Torre | Pergaminho | Missões (contratos, promoção) | H10–H13, H19, H20, contratos |
| Avaliadora | Sora | Avaliadora de Pedras | Saguão da Torre | Pedra mágica e lupa | Vender | H07 |
| Ferreiro | Hagan | Ferreiro do Martelo Torto | Ferraria | Martelo | Comprar (catálogo) | H26, S01 |
| Brida | Velha Brida | Armadureira | Armaduraria | Elmo | Comprar (catálogo) | S02 |
| Merceeiro | Tomé | Merceeiro | Mercearia | Pão e faca | Comprar | — |
| Alquimista | Nym | Alquimista do Frasco Azul | Alquimia | Frasco | Comprar | S03 |
| Taverneira | Rosa | Taverneira do Javali Bêbado | Taverna | Caneca | Comprar (refeição, quarto) | D02 |
| Sacerdotisa | Irmã Celene | Sacerdotisa da Chama Branca | Templo | Vela | Comprar (catálogo) | H17, D03 |
| Joalheiro | Lucien | Joalheiro Celeste | Torre, andar de lojas | Gema | Comprar (catálogo) | S06 |
| ArmeiroTorre | Kael | Arsenal Superior | Torre | Espada de mithril | Comprar (catálogo) | — |
| ForjadoraTorre | Varga | Forja das Alturas | Torre | Escudo de escamas | Comprar (catálogo) | — |
| Bibliotecario | Mestre Aurélio | Biblioteca dos Grimórios | Torre | Livro flutuante | Comprar (catálogo) | E04 |
| Antiquario | Velho Sallow | Antiquário das Relíquias | Torre | Coração de cristal e lanterna | Comprar (catálogo) | E02 |
| Acessorios | Zéfira | Acessórios Vento Norte | Torre | Capa dobrada | Comprar (catálogo) | — |
| Familia_Aurora / _FerroRubro / _LuaPrateada / _Trevo | Recrutador(a) | Recrutadores das famílias | Sedes das famílias | Estandarte da família | Entrar na família | — |

- Os recrutadores são gerados a partir de `GameConfig.Familias` (`perfilFamilia`): tabardo, capa e estandarte na cor da família.
- "Missões que oferece" segue `MissoesDados` (quem **dá** a missão; a lista de quem recebe está em [08_MISSOES.md](DOCUMENTACAO/08_MISSOES.md)).

### O que cada perfil guarda (`NPCPerfis.Lista`)
- **Nome, Titulo, Cor** (cor do tema no diálogo).
- **Visual:** pele, rosto (olhos, sobrancelha, boca, cores), roupa (camisa, calça, sapato), escala do corpo, pose e a lista `Pecas`:
  - cabelo, barba, bigode, tapa-olho, cicatriz, óculos, monóculo, elmo, lenço, capuz, véu, chapéus, auréola;
  - cinto, couraça, peitoral, tabardo, ombreiras, braceletes, luvas, gravata, saia, manto, avental, capa, colete, casaco, corpete, faixa, bolsa, bandoleira, cachecol, colar, toalha, grevas, botas;
  - espada nas costas, pergaminhos nas costas, alaúde, livro flutuante, perna de pau, prótese de braço, prótese de mão;
  - o que segura em cada mão (`{"Mao", "D"/"E", item}`).
- **Falas:** `Saudacao`, `Conversas` (escolhidas ao acaso a cada "Conversar") e `Despedida`.
- **Opcoes:** botões de serviço (`{ Rotulo, Balcao = { Tipo, Id } }`).

## 2. Modelos (`NPCModelos`) ✅
- Cada NPC é montado em blocos, no mesmo estilo dos personagens das animações.
- Cada peça leva o atributo **`G`** (grupo): Cabeca, BD (braço direito), BE (braço esquerdo), Tronco, Fixo, Flutua.
- O modelo guarda os pivôs do pescoço e dos ombros e o atributo `Perfil` (id do perfil).
- Etiqueta com nome e título acima da cabeça.
- Ao iniciar o servidor, `NPCModelos.AtualizarMapa(Map)` troca os NPCs antigos do mapa assado pelos modelos novos, no mesmo lugar (prompt "Falar", tipo `Pessoa`).

## 3. NPCs vivos (`NPCsVivos.client`) ✅
Só no cliente, só nos NPCs perto da câmera:
- respiração;
- a cabeça acompanha o jogador quando ele chega perto;
- gesto com o braço enquanto fala (atributo local `Falando`, ligado pelo diálogo);
- objetos que flutuam (livro do Aurélio).

## 4. Diálogo estilo Persona (`DialogoNPC.client`) ✅
1. O jogador aperta o prompt "Falar". O servidor:
   - dispara o evento de missão "Falar";
   - manda `Net.AbrirConversa { Perfil, Modelo, Missoes }`.
2. Ao abrir:
   - faixas de cinema em cima e embaixo;
   - retrato do NPC sobre um painel inclinado na cor dele, piscando e mexendo a boca;
   - placa de nome torta;
   - texto que aparece letra por letra;
   - a câmera vai para a altura dos olhos do NPC (para antes de paredes) e esconde só para o jogador o que tapa o rosto;
   - o HUD some durante a conversa.
3. **Menu em cascata:**
   - **Conversar:** uma conversa ao acaso do perfil.
   - **Botão de serviço** ("Comprar", "Treinar", "Vender", "Bestiário", "Missões", "Aprender magias"): pede ao servidor (`Net.AcaoConversa`, a até 22 studs) e abre a janela do balcão.
   - **Entrar na família** (só recrutadores): `Net.Balcao("EntrarFamilia", id)`.
   - **Missão / Missão (nova) / Missão (entregar)**: só aparece se o NPC tiver missão para o jogador. Fluxo em [08_MISSOES.md](DOCUMENTACAO/08_MISSOES.md).
   - **Sair:** fala de despedida.
4. **Teclas:** W/S ou setas escolhem; Enter, Espaço ou E confirmam e avançam o texto; Esc sai. O mouse também funciona.
- Rótulos longos (mais de 14 letras) encolhem para caber no botão.

## 5. Prompts antigos (legado)
`WorldInteractions` ainda entende prompts de tipo `NPC`, `Loja`, `Familia`, `Altar` e `Bau`:
- `Altar` → abre a roleta de raça.
- `Bau` → abre o baú.
- `NPC` dos balcões (Avaliadora, Catalogadora, Bram, Doran, Ysolde) e `Loja` que vende → abre a janela do balcão direto.
- Os demais → caixa de diálogo simples (`Net.Dialog` / `HUD.client`) com as falas do `GameConfig.NPCs`. É o caso do **Mural de Missões** da Guilda.

Com a troca de modelos, quase todos os NPCs passaram a usar o tipo `Pessoa` (diálogo Persona).


---

# 10 — Interface e controles

Scripts: `Controles.client.lua`, `CombateDinamico.client.lua`, `Aventura.client.lua` (HUD e janelas), `Missoes.client.lua` (rastreador), `HUD.client.lua` (avisos e diálogo simples), `DialogoNPC.client.lua`, `CharacterCreation.client.lua`, `RoletaUI.lua`.

## 1. Todas as teclas

| Tecla | Ação | Script |
|---|---|---|
| Clique esquerdo (segurar) | Atacar no ritmo da arma (saca a arma se estiver guardada) | Controles |
| Clique direito (segurar) | Bloquear (parry se for no tempo certo) | Controles |
| Q | Rolar (esquiva; esquiva perfeita no tempo certo) | Controles |
| Shift | Correr | Controles |
| Z | Sacar / guardar a arma | Controles |
| F | Habilidade da classe (cura do Clérigo) | Controles |
| 1 a 7 | Usar o item do espaço da barra | Controles |
| R, T, G, X (segurar e soltar) | Carregar e lançar a magia do espaço 1 a 4 | CombateDinamico |
| Espaço (repetido) | Empurrar a barra no clash | CombateDinamico |
| C | Ficha do Aventureiro | Aventura.client |
| B | Mochila | Aventura.client |
| M | Mapa do andar | Aventura.client |
| J | Diário de Missões | Aventura.client |
| K | Grimório (ou a Roleta do Dom, se ainda não tiver Dom) | Aventura.client |
| Esc | Fecha a janela aberta / sai do diálogo | Aventura.client, DialogoNPC |
| W/S, setas, Enter, Espaço, E | Navegar no diálogo dos NPCs | DialogoNPC |
| E (prompt) | Falar com NPC, abrir baú, usar o Altar | ProximityPrompt |

- A mochila e a vida padrão do Roblox ficam desligadas (`SetCoreGuiEnabled`).
- Ao perder o foco da janela do jogo, o ataque, o bloqueio e a corrida param (nada fica preso).
- O aviso de controles aparece 7 s depois de criar o personagem. Uma linha de dicas fica no canto inferior direito.

## 2. HUD ✅

| Parte | Posição | O que mostra |
|---|---|---|
| Painel de status | Canto inferior esquerdo | Selo do rank (letra colorida), barras de Vida, Mana, Fome e Cansaço, linha de estado |
| Barra de itens | Centro inferior | 5–7 espaços com número, cor do item, quantidade e recarga das poções |
| Barra de magias | Perto da barra de itens | 4 espaços (R, T, G, X), recargas e medidor de carga |
| Minimapa | Canto inferior direito | Só dentro do labirinto: blocos explorados, posição e direção do jogador |
| Rastreador de missões | Lado direito, a 30% da altura | História + missão seguida + quantas estão prontas; "J: diário de missões" |
| Avisos | Topo | Título + texto (fila de avisos do servidor) |
| Crachá | Acima da cabeça | Nome, rank, raça e classe |

A **linha de estado** mostra, nesta ordem: EM COMBATE, SANGRANDO, BLOQUEANDO, COM FOME / FAMINTO, CANSADO / EXAUSTO. Sem nada disso, mostra "Cidade" ou "Masmorra — Andar N".

## 3. Janelas ✅
Só uma janela aberta por vez. Elas se atualizam sozinhas quando chega um estado novo do servidor. As janelas de balcão fecham se o jogador se afastar mais de 20 studs.

| Janela | Como abre | Conteúdo |
|---|---|---|
| Ficha do Aventureiro | C | Rank, multiplicador, classe, valis; 6 atributos (barra 0–999, letra, valor efetivo); vida, mana, velocidade, redução, crítico; maestrias usadas (bônus e técnicas por letra); requisitos de promoção (OK/FALTA); membros perdidos e próteses |
| Mochila | B | Mochila atual e limite; valor estimado; pedras (tipo, nível, quantidade, preço); espólios; consumíveis |
| Mapa | M | Mapa grande do andar com névoa; legenda das cores |
| Diário de Missões | J | Ver [08_MISSOES.md](DOCUMENTACAO/08_MISSOES.md) |
| Grimório | K | 4 espaços (clicar escolhe o espaço) e as magias conhecidas (pôr/tirar do espaço). Avisa se a arma atual não permite a magia |
| Roleta do Dom | K (sem Dom) ou sozinha na 1ª vez na cidade | Nome sorteado com animação, Girar (N restantes), Ficar com este Dom |
| Loja | Botão "Comprar" do NPC | Fala do vendedor, valis, produtos com Comprar; ou o catálogo, se a loja ainda não vende |
| Oficina de Próteses | Otto | Prótese de madeira e de ferro para cada membro perdido |
| Avaliadora | Sora | Pedras e espólios com valor; "Vender tudo por X valis" |
| Catalogadora | Mirela | Cada espécie (??? se nunca vista), abates, raridade, valor ou "registrada"; botão "Registrar N espécie(s)" |
| Bram | Bram | Seus contratos (Entregar/Abandonar), quadro de contratos (Aceitar), promoção de rank |
| Treinador | Doran | Excelia e valis; treinar cada atributo (até C); trocar de arma |
| Mestra Arcana | Ysolde | Todas as magias por raridade: "Já sabe", "Só o destino", "Precisa X" ou preço |

Cada ação de balcão mostra uma linha de status: verde se deu certo, vermelha com o motivo se não deu.

## 4. Avisos (`HUD.client`) ✅
- `Net.Notify(título, texto)`: caixa no topo que some sozinha.
- `Net.Dialog { Titulo, Texto }`: caixa de diálogo simples (NPCs, lojas e famílias antigos, Mural).
- `Net.AbrirRoleta`: abre a roleta de raça (Altar do Destino), usando `RoletaUI`.

## 5. Efeitos de tela
- Números de dano flutuantes (crítico maior; "Esquivou!" etc.).
- Tremor de câmera, "soco" de FOV, flash de cor e *hit-stop* (parry, clash, golpes fortes).
- Contorno vermelho e aviso quando um monstro prepara o bote.
- Barra de clash no centro durante a disputa.
- Medidor de carga da magia.

## 6. Tela de criação e roleta de raça
- Ver [02_PERSONAGEM.md](DOCUMENTACAO/02_PERSONAGEM.md).
- `RoletaUI.Criar(pai, raça inicial, opções)` monta o painel do gacha:
  - carta da raça atual;
  - roleta animada;
  - giros restantes e garantia;
  - campo de código;
  - botões de Robux.
- É usada na criação e no Altar do Destino.


---

# 11 — Arquitetura técnica

## 1. Onde fica cada script
Os arquivos ficam em `src/`, numa pasta com o nome do serviço do Roblox. O arquivo `DanMachi.rbxlx` tem uma cópia de todos (ver sincronização em [13_PIPELINE_E_FERRAMENTAS.md](DOCUMENTACAO/13_PIPELINE_E_FERRAMENTAS.md)).
Sufixos: `.server.lua` = Script, `.client.lua` = LocalScript, `.lua` = ModuleScript.

### ReplicatedStorage (módulos compartilhados)

| Arquivo | Tipo | Papel |
|---|---|---|
| `GameConfig.lua` | Dados | Raças, classes, sinergias, roupas, paletas, códigos, Robux, famílias, lojas, NPCs antigos, temas da masmorra |
| `Regras.lua` | Dados + fórmulas | Ranks, letras, maestrias, armas, combate, magias, treino, sobrevivência, itens, mochilas, pedras, monstros, baús, morte, mutilação, próteses, técnicas |
| `MissoesDados.lua` | Dados + funções | Todas as missões e leitura de progresso |
| `NPCPerfis.lua` | Dados | Os 25 NPCs + recrutadores |
| `Labirintos.lua` | Dados | Os 15 andares em texto + funções de grade |
| `Net.lua` | Infra | Cria/espera todos os RemoteEvents e RemoteFunctions |
| `GolpesInfo.lua` | Regras | Prefixo de animação, velocidade e instante de impacto de cada golpe |
| `AnimadorCombate.lua` | Cliente | Toca as animações do Blender nas juntas do R15, em camadas |
| `AnimacoesDados.lua` | Gerado (Blender) | 73 animações em quatérnios por quadro |
| `ArmasVisuais.lua` | Gerado (Blender) | Peças em bloco de cada arma |
| `ArmasMalhas.lua` | Gerado (Blender) | Peças das 540 armas modeladas |
| `BainhasArmas.lua` | Gerado (Blender) | Onde cada arma fica guardada + bainhas e correias |
| `BainhaArma.lua` | Servidor + cliente | Sacar/guardar: troca a solda da arma na hora certa |
| `EquipMalhas.lua` | Gerado (Blender) | Peças dos equipamentos vestíveis (armaduras, roupas, chapéus, anéis, colares) |
| `MalhasManifest.lua` | Gerado (Blender) | Posição, tamanho e canal de cor das malhas de roupa e raça |
| `Outfits.lua` | Servidor + cliente | Veste roupas e equipamentos, rosto, tinge cabelo, recolore |
| `RaceVisuals.lua` | Servidor | Traços da raça e aura do elemento |
| `RostoPintado.lua` | Servidor + cliente | Rosto 2D e piscada |
| `RoletaUI.lua` | Cliente | Painel da roleta de raça |

### ServerStorage (módulos do servidor)

| Arquivo | Papel |
|---|---|
| `Aventura.lua` | Núcleo da gameplay: estado de execução, perfil v4, atributos efetivos, status no personagem, buffs, atordoamento, treino pelo uso, XP, promoção, membros, dano no jogador, mochila, sincronização, **barramento de eventos** |
| `Missoes.lua` | Motor das missões |
| `MapGenerator.lua` | Gera o mapa inteiro (cidade, torre, masmorra, salas de criação, luz) |
| `NPCModelos.lua` | Monta os NPCs em blocos |

### ServerScriptService (scripts do servidor)

| Arquivo | Papel |
|---|---|
| `PlayerData.server.lua` | DataStore, perfil, criação de personagem, aparência, gacha de raça, códigos, Robux, sala de criação, nascimento |
| `Combate.server.lua` | Armas na mão, bainha, monstros (corpo, IA, morte, espólios), ataques, clash, esquiva, bloqueio, corrida, magias, barra de itens, habilidade |
| `Sobrevivencia.server.lua` | Fome, cansaço, regeneração, sangramento, morte na masmorra, mapa explorado |
| `Comercio.server.lua` | Todas as ações de balcão (`Net.Balcao`) |
| `Missoes.server.lua` | Liga o motor de missões aos eventos e ao `Net.Missao` |
| `WorldInteractions.server.lua` | Portais, prompts, baús, troca dos NPCs do mapa |
| `MapBuilder.server.lua` | Gera o mapa no Play se ele não estiver assado |

### StarterPlayerScripts (scripts do cliente)

| Arquivo | Papel |
|---|---|
| `CharacterCreation.client.lua` | Tela de criação |
| `Controles.client.lua` | Entrada de combate, bainha, efeitos (dano, cortes, projéteis, cura) |
| `CombateDinamico.client.lua` | Magias (entrada, medidor, visuais), clash, câmera, *hit-stop* |
| `AnimacaoCombate.client.lua` | Liga os eventos às animações de cada personagem |
| `AnimacaoMonstros.client.lua` | Anima as formigas pelas juntas |
| `Aventura.client.lua` | HUD, minimapa, janelas C/B/M/J/K e balcões |
| `Missoes.client.lua` | Rastreador de missões |
| `DialogoNPC.client.lua` | Diálogo estilo Persona |
| `HUD.client.lua` | Avisos, diálogo simples, Altar |
| `NPCsVivos.client.lua` | Animação dos NPCs |
| `LuzMasmorra.client.lua` | Luz de cada tema da masmorra |
| `RoupasVivas.client.lua` | Balanço de capas, saias e caudas |
| `PiscarRostos.client.lua` | Piscada dos rostos |

## 2. Ordem de início do servidor
1. `MapBuilder`: se não houver `Workspace.Map`, gera o mapa. O mapa marca o atributo `Built = true`.
2. `Combate`, `WorldInteractions` e outros esperam `Map:GetAttribute("Built")`.
3. `Combate` cria as pastas `Workspace.Monstros` e `Workspace.Espolios` e faz nascer um monstro em cada `SpawnMonstro`.
4. `WorldInteractions` troca os NPCs do mapa (`NPCModelos.AtualizarMapa`) e liga portais e prompts.
5. `PlayerData`: ao entrar, carrega o perfil; ao nascer, aplica aparência e status e chama as funções de `Aventura.AoPronto`:
   - `Combate`: equipa a arma e limpa estados presos;
   - `Missoes.server`: completa o perfil de missões e roda `Verificar`.

## 3. Fluxo cliente ↔ servidor
- O cliente **pede** (RemoteEvent/RemoteFunction). O servidor **valida e decide**.
- O servidor devolve o estado:
  - `Net.Estado`: retrato do perfil (`Aventura.Publico`), com debounce de 0,15 s;
  - atributos no Player e no personagem (barras, recargas, estados);
  - `Net.Efeito` para todos (visuais).
- Proteções:
  - limite de frequência (balcão e missões: 0,25 s; giro de raça: 1,5 s; clash: ~16 toques/s);
  - checagem de distância (NPC: 22–24 studs; mapa: 4 blocos);
  - validação de tipos de todos os argumentos.

### Barramento de eventos de gameplay (novo)
`Aventura.Evento(player, tipo, dados)` chama cada função de `Aventura.AoEvento` dentro de um `pcall`. Hoje só as missões escutam.

| Evento | Dados | Disparado em |
|---|---|---|
| Abater | Especie, Andar | `Aventura.RegistrarAbate` |
| Pedra | Tipo, Andar, Qtd | `Aventura.AdicionarPedra` |
| Bloqueio | — | `Aventura.DanoNoJogador` |
| Falar | Npc | `WorldInteractions` (prompt Pessoa) |
| Andar | Andar, Anterior | Portal |
| Bau | Andar | `abrirBau` |
| Comprar | Item | `Comercio` |
| Vender, Treinar, AprenderMagia, Promover, EntrarFamilia | — | `Comercio` |
| Catalogar | Qtd | `Comercio` |
| Feito | Id | `Combate.morrer` |
| Parry, EsquivaPerfeita | — | `Combate.resolverMordida` |
| Finalizador | — | `Combate` (ataque) |
| Clash | — | `Combate` (clash vencido) |
| Magia | Id, Carga | `Combate.lancarMagia` |
| Morte | Andar | `Sobrevivencia.aoMorrer` |

## 4. Remotes (`Net.lua`)

| Nome | Tipo | Direção | Uso |
|---|---|---|---|
| GetProfile | Function | C→S | Perfil público para a tela de criação |
| CreateCharacter | Function | C→S | Envia a ficha criada |
| AtualizarPrevia | Event | C→S | Aparência durante a criação |
| Girar | Function | C→S | Gasta 1 giro de raça |
| ResgatarCodigo | Function | C→S | Código promocional |
| AbrirRoleta | Event | S→C | Abre a roleta (Altar) |
| Notify | Event | S→C | Aviso rápido |
| Dialog | Event | S→C | Caixa de diálogo simples |
| Estado | Event | S→C | Estado completo do perfil |
| Efeito | Event | S→todos | Efeitos visuais |
| Atacar | Event | C→S | Ataque (direção da mira) |
| Esquivar | Event | C→S | Rolamento |
| Bloquear | Event | C→S | Liga/desliga bloqueio |
| Correr | Event | C→S | Liga/desliga corrida |
| UsarItem | Event | C→S | Espaço da barra (1–7) |
| Habilidade | Event | C→S | Habilidade da classe (F) |
| Explorar | Event | C→S | Blocos do mapa revelados |
| AbrirBalcao | Event | S→C | Abre a janela de loja/balcão |
| Balcao | Function | C→S | Ações de balcão (ver abaixo) |
| Clash | Event | S↔C | Início/barra/fim; cliente manda "Apertar" |
| Magia | Event | C→S | Iniciar / Soltar / Cancelar carga; Equipar espaço |
| AbrirConversa | Event | S→C | Abre o diálogo (perfil, modelo, missões) |
| AcaoConversa | Event | C→S | Opção do diálogo que precisa do servidor |
| Bainha | Event | C→S | Sacar (true) / guardar (false) |
| Missao | Function | C→S | Aceitar / Entregar (perto do NPC) / Abandonar / Rastrear |

**Ações de `Net.Balcao`:** Comprar (item, `Mochila:X`, `Servico:X`, `Protese:Tipo:Membro`), VenderTudo, Bestiario, AceitarMissao, EntregarMissao, AbandonarMissao, EntrarFamilia, Promover, Treinar, AprenderMagia, TrocarArma, GirarDom, AceitarDom.
Toda resposta tem a forma `{ ok, msg | erro, ... }`.

## 5. Atributos usados como estado

### No Player

| Atributo | Significado |
|---|---|
| Criado, NomePersonagem, Raca, Classe, Familia | Dados do personagem |
| Giros, GirosSemRaro | Gacha de raça |
| Forca, Resistencia, Destreza, Agilidade, Magia | Atributos de criação |
| Mod_<nome> | Modificadores % |
| Andar | 0 = cidade; 1–15 = andar da masmorra |
| NaSalaCriacao, RenascerNaTorre | Fluxo de criação e morte |
| Fome, Cansaco | Barras |
| EmCombate, Correndo, Bloqueando, Sangrando | Estados |
| Buff_<nome> | Fim do buff (tempo do servidor) |
| RecargaMagia_<id>, RecargaPocaoAte, RecargaHabilidadeAte | Recargas |

### No personagem

| Atributo | Significado |
|---|---|
| Mana, ManaMax | Mana atual e máxima |
| Mod_<nome> | Modificadores |
| ArmaVisual | Visual da arma (prefixo das animações) |
| ArmaSacada | Arma na mão (true) ou guardada (false) |
| Carregando, CargaInicio | Magia em carga |
| AtordoadoAte, EmClash, Encanto, RolouEm | Estados de combate |

### Outros
- **Monstro:** `Estado`, `AtordoadoAte`, `BoteAte`, `LentoAte`.
- **Espólio:** `TipoEspolio`, `IdEspolio`, `Nivel`, `Criado`, `Dono`.
- **NPC:** `Perfil`. **Peça de NPC:** `G`, `RelCF`.
- **Mapa:** `Built`.
- **Portal:** `Destino`. **Destino:** `Titulo`, `Mensagem`.
- **Prompt:** `Tipo`, `Id`.
- **SpawnMonstro:** `Andar`, `Especie`, `NivelMonstro`.
- **Workspace (teste):** `TesteJanelaParry`, `TesteJanelaClash` (sobrescrevem as janelas de tempo).

## 6. Perfil salvo (DataStore `PerfisLumora_v1`, chave `jogador_<UserId>`)
- Salvo ao sair, a cada 2 min, no fechamento do servidor e depois de ações importantes.
- **Só funciona com o jogo publicado** e "Enable Studio Access to API Services" ligado. Sem isso o jogo roda, mas nada é salvo (aviso no Output).

| Campo | Tipo | Descrição |
|---|---|---|
| Versao | número | 4 |
| Criado, Nome, Raca, Classe | | Ficha |
| Pele, CorOlhos, CorCabelo | hex | Cores |
| Altura, Largura, Profundidade, Cabeca | número | Corpo |
| Olhos, Sobrancelha, Boca | id | Rosto |
| TingirCabelo, MarcasRaca | bool | |
| Cabelo | AssetId | 0 = careca |
| Roupa, CoresRoupa | id, {P,S,M,C} | Vestes |
| Valis | número | Começa em 150 |
| Giros, GirosSemRaro, CodigosUsados, Recibos | | Gacha e compras |
| Familia | id ou nil | |
| Atributos | {Forca…Magia} | Talento de criação |
| Membros | {membro = "Natural" / "Perdido" / id da prótese} | |
| Inventario | lista | Arma inicial (não usado depois) |
| Rank | letra | F…S |
| Pontos, Legado | {atributo = número} | Treino e herança de ranks |
| Maestrias | {id = pontos} | |
| Fome, Cansaco | 0–100 | |
| Mochila | id | Couro / Viajante / Expedicao |
| Pedras | {"Tipo:nível" = qtd} | |
| Drops | {id = qtd} | |
| Consumiveis | {id = qtd} | |
| Bestiario, BestiarioPago | {espécie = n / true} | |
| Feitos | {Rainha = true, ...} | |
| Baus | {id = os.time} | Recarga por baú |
| Mapas | {"andar" = "0101..."} | Névoa de guerra |
| Magias, SlotsMagia | {id = true}, [1..4] | |
| Dom, DomSorteado, GirosDom, PityDom | | Roleta do Dom |
| Excelia | número | |
| ArmaEscolhida | id | Arma escolhida no Doran |
| MissoesAtivas | {id = {P = {...}}} | Progresso por objetivo |
| MissoesConcluidas | {id = vezes} | |
| MissoesTempo | {id = os.time} | Recarga das repetíveis |
| MissaoRastreada | id | Missão seguida no rastreador |

Migrações automáticas:
- pele em índice → hex;
- raça "Fera" → linhagem;
- nível/XP antigos removidos;
- missão única antiga → `MissoesAtivas`.

## 7. Estado de execução (não salvo): `Aventura.Estado(player)`
- **Uso, UsoMaestria:** pesos de treino da luta atual.
- **UltimoCombate, Invulneravel, Bloqueando, Correndo.**
- **Recargas:** ProximoAtaque, ProximaEsquiva, ProximaPocao, ProximaHabilidade.
- **Combate:** Combo, UltimoGolpe, BloqueioInicio, EsquivaInicio, ContraAte, AtordoadoAte, Clash, Carga, RecargasMagia.
- **Efeitos:** Buffs, Encanto.
- **Derivados em cache:** Sangrando, VelBase, Deriv, Efetivos.


---

# 12 — Referência de funções

Todas as funções de todos os scripts de `src/`, arquivo por arquivo, com o número da linha (em 11/12/2026).
- `Modulo.Funcao` = função pública (outros scripts chamam).
- `local funcao` = auxiliar interna.
- Arquivos só de dados gerados (`AnimacoesDados`, `ArmasMalhas`, `EquipMalhas`, `ArmasVisuais`, `BainhasArmas`, `MalhasManifest`) não têm funções.

---

## ReplicatedStorage

### `GameConfig.lua`
| Linha | Função | O que faz |
|---|---|---|
| 78 | `local somar(a, b)` | Soma duas tabelas de bônus (base Fera + linhagem), tirando zeros |
| 283 | `GameConfig.Hex(c)` | Color3 → "RRGGBB" |
| 286 | `GameConfig.DeHex(s, padrao)` | "RRGGBB" → Color3 (ou o padrão) |
| 354 | `GameConfig.TemOpcao(lista, id)` | A lista de opções tem esse id? |
| 566 | `local acharPorId(lista, id)` | Busca item por Id |
| 575 | `GameConfig.GetRaca(id)` | Dados da raça |
| 579 | `GameConfig.GetClasse(id)` | Dados da classe |
| 583 | `GameConfig.GetFamilia(id)` | Dados da família |
| 587 | `GameConfig.GetRoupa(id)` | Dados da roupa |
| 592 | `GameConfig.CoresDaRoupa(roupa, escolhidas, pele)` | Cores e materiais de cada canal da roupa |
| 610 | `GameConfig.RacaCombina(raca, alvo)` | Raça igual ao alvo ou do mesmo grupo ("Fera") |
| 618 | `GameConfig.GetSinergia(raca, classe)` | Sinergia da combinação |
| 627 | `GameConfig.GetTemaMasmorra(andar)` | Tema do andar |
| 637 | `GameConfig.ChanceRaca(id)` | Chance (%) da raça no giro |
| 647 | `GameConfig.SortearRaca(rng, garantido)` | Sorteia uma raça (garantido = só Raro+) |
| 667 | `GameConfig.CalcularAtributos(raca, classe)` | Atributos iniciais (10 + bônus) |
| 685 | `GameConfig.CalcularModificadores(raca, classe)` | Soma modificadores da raça + sinergia |
| 706 | `GameConfig.Derivados(atrib, mods)` | Vida/vel./pulo/mana da tela de criação (fórmula antiga) |
| 720 | `GameConfig.ListaModificadores(mods)` | Textos "+15% Dano físico" para a interface |
| 732 | `GameConfig.NovoPerfil()` | Perfil novo (v3) |

### `Regras.lua`
| Linha | Função | O que faz |
|---|---|---|
| 34 | `Regras.Letra(pontos)` | Pontos → letra F…S |
| 44 | `Regras.IndiceLetra(letra)` | Letra → posição (1…7) |
| 54 | `Regras.ValorAtributo(base, pontos, legado, rank)` | Valor efetivo do atributo |
| 75 | `Regras.GetMaestria(id)` | Dados da maestria |
| 84 | `Regras.BonusMaestria(pontos)` | 1 + pontos/1500 |
| 273 | `Regras.SortearMagia(rng, pesos, filtro)` | Sorteia raridade e depois magia (Dom, grimórios) |
| 314 | `Regras.PodeUsarMagia(magia, tipoArma)` | Arco/corpo a corpo exigidos |
| 327 | `Regras.CargaMagia(magia, segundos)` | (carga 0..1, multiplicador) |
| 332 | `Regras.CustoMagia(magia, carga)` | Mana gasta |
| 337 | `Regras.PelaCarga(par, carga)` | Interpola {mín, máx} pela carga |
| 360 | `Regras.ReducaoDano(resistencia)` | r/(r+60), máx. 60% |
| 432 | `Regras.PrecoPedra(tipo, nivel)` | Preço de venda da pedra |
| 524 | `Regras.Derivados(ef, mods)` | Vida, mana, velocidade, pulo, redução, crítico |
| 540 | `Regras.BonusAtributo(valor)` | 1 + valor/50 |

### `MissoesDados.lua`
| Linha | Função | O que faz |
|---|---|---|
| 455 | `M.Get(id)` | Missão pelo id |
| 459 | `M.EntregaDe(m)` | NPC de entrega (nil se AutoEntrega) |
| 467 | `M.ProximaHistoria(concluidas)` | Próxima missão da história |
| 476 | `M.CapituloDe(id)` | Capítulo |
| 489 | `local feita(ctx, id)` | Missão já concluída? |
| 493 | `M.RequisitosOk(m, ctx)` | Rank / missão / história exigidos |
| 512 | `M.Disponivel(m, ctx)` | Pode aceitar agora? (+ motivo) |
| 534 | `M.TempoTexto(seg)` | Tempo legível |
| 545 | `M.NomeNpc(id)` | Nome curto |
| 550 | `M.NpcComTitulo(id)` | "Bram, o Mestre de Missões" |
| 558 | `local nomeEspecie(id)` | Nome do monstro |
| 563 | `local faixaAndar(o)` | "no Andar 3", "a partir do Andar 6"… |
| 572 | `local nomeEntrega(o)` | Nome do item/drop/pedra a entregar |
| 588 | `M.TextoObjetivo(o)` | Texto do objetivo |
| 643 | `M.QtdNaMochila(o, inv)` | Quantidade do item a entregar na mochila |
| 664 | `M.ProgressoObjetivo(o, registrado, inv)` | (atual, total) |
| 673 | `M.Cumprida(m, ativa, inv)` | Todos os objetivos completos? |
| 687 | `M.ObjetivoAtual(m, ativa, inv)` | Primeiro objetivo que falta |
| 697 | `M.TextoRecompensa(r)` | Texto da recompensa |
| 746 | `M.DoNpc(npc, ctx, inv)` | (prontas, novas, em andamento) daquele NPC |

### `NPCPerfis.lua`
| Linha | Função | O que faz |
|---|---|---|
| 17 | `local rgb(r, g, b)` | Atalho de Color3 |
| 578 | `local perfilFamilia(fam)` | Monta o perfil do recrutador da família |
| 604 | `NPCPerfis.Obter(id)` | Perfil pelo id (inclui `Familia_<id>`) |
| 619 | `NPCPerfis.DePrompt(tipo, id)` | Converte um prompt antigo do mapa no id do perfil |
| 636 | `NPCPerfis.Missao(perfil)` | Missão "vitrine" antiga do GameConfig (não usada no menu) |
| 644 | `NPCPerfis.Opcoes(perfil)` | Botões do menu: Conversar, serviços, Entrar na família, Sair |

### `Labirintos.lua`
| Linha | Função | O que faz |
|---|---|---|
| 521 | `Labirintos.Mundo(andar, linha, coluna)` | Centro do bloco no mundo |
| 529 | `Labirintos.Bloco(andar, pos)` | Bloco de uma posição |
| 539 | `Labirintos.Tamanho(andar)` | (linhas, colunas) |
| 545 | `Labirintos.Em(andar, linha, coluna)` | Caractere do bloco (fora = "#") |

### `Net.lua`
Sem funções: no servidor cria a pasta `Remotes` e cada remote; no cliente espera por eles. Lista em [11_ARQUITETURA.md](DOCUMENTACAO/11_ARQUITETURA.md#4-remotes-netlua).

### `GolpesInfo.lua`
| Linha | Função | O que faz |
|---|---|---|
| 24 | `local Dados()` | Carrega `AnimacoesDados` sob demanda |
| 33 | `GolpesInfo.Prefixo(visual)` | Visual da arma → prefixo das animações |
| 43 | `GolpesInfo.NomeGolpe(prefixo, combo, finalizador)` | Nome da animação do golpe |
| 56 | `GolpesInfo.Velocidade(prefixo)` | Ritmo da arma |
| 61 | `GolpesInfo.Impacto(nome, velocidade, n)` | Segundos até o n-ésimo impacto |
| 72 | `GolpesInfo.Impactos(nome, velocidade)` | Todos os impactos |
| 83 | `GolpesInfo.ImpactoDoGolpe(visual, combo, finalizador)` | Impacto do golpe atual |

### `AnimadorCombate.lua`
| Linha | Função | O que faz |
|---|---|---|
| 61 | `local suave(x)` | Curva de suavização |
| 67 | `local quadro(anim, junta, t)` | Pose da junta no tempo t (interpolada) |
| 92 | `local obterRig(modelo)` | Juntas Motor6D do R15 e camadas do personagem |
| 119 | `AnimadorCombate.Existe(nome)` | A animação existe? |
| 123 | `AnimadorCombate.Duracao(nome)` | Duração |
| 129 | `AnimadorCombate.Tocar(modelo, nome, vel)` | Toca uma ação (camada Ação) |
| 149 | `local definirLaco(r, campo, nome, entrada, saida)` | Troca um laço com transição cruzada |
| 176 | `AnimadorCombate.Estado(modelo, nome)` | Laço de estado (bloqueio, carga, clash, atordoado) |
| 184 | `AnimadorCombate.Porte(modelo, nome)` | Laço de porte da arma |
| 192 | `AnimadorCombate.Guarda(modelo, nome)` | Laço de guarda |
| 199/204/209 | `GuardaAtual`, `EstadoAtual`, `PorteAtual` | O que está tocando |
| 214 | `local avancarPeso(c, dt)` | Entrada/saída do peso da camada |
| 222 | `local tempoDe(c, anim, agora)` | Tempo dentro da animação (laço ou não) |
| 231 | `local aplicar(...)` | Mistura a pose da camada no Transform da junta |

### `BainhaArma.lua`
| Linha | Função | O que faz |
|---|---|---|
| 29 | `local Anims()` | Carrega `AnimacoesDados` sob demanda |
| 37 | `BainhaArma.Dados(char)` | Dados da bainha da arma atual + prefixo |
| 42 | `BainhaArma.Tem(char)` | A arma tem lugar para guardar? |
| 47 | `local baseNaMao(mao)` | CFrame da base da arma na mão |
| 52 | `BainhaArma.Aplicar(char, mao, guardada)` | Troca Part0/C0 das soldas de uma mão |
| 83 | `BainhaArma.AplicarTodas(char, guardada)` | Para as duas mãos |
| 90 | `BainhaArma.MontarPecas(char)` | Cria bainhas de couro e correias |
| 139 | `BainhaArma.Sacada(char)` | Arma na mão? |
| 151 | `BainhaArma.Livre(char)` | Sem sacar/guardar em andamento? |
| 155 | `BainhaArma.Ocupado(char)` | Sacando/guardando agora? |
| 160 | `BainhaArma.SacouEm(char)` | Quando sacou (para a guarda) |
| 165 | `BainhaArma.TrocarComAtraso(char, sacar, aceitar)` | Troca a solda no instante "Troca" da animação |
| 187 | `BainhaArma.Tocar(char, sacar)` | Toca `_Sacar`/`_Guardar` e agenda a troca |
| 215 | `BainhaArma.Pedir(sacar)` | Cliente local: prevê e avisa o servidor |
| 231 | `BainhaArma.Recebido(char, valor)` | Atributo mudou: toca se ainda não tocou |
| 245/249 | `Conhecer(char)`, `Esquecer(char)` | Registra/limpa o personagem |

### `Outfits.lua`
| Linha | Função | O que faz |
|---|---|---|
| 28 | `local pastaMalhas()` | Pasta `ReplicatedStorage.Malhas` |
| 41 | `local colar(pasta, entrada, char, cor, material, fonte)` | Clona a malha, escala pela parte do corpo, solda |
| 87 | `local equipManifesto()` | Manifesto dos equipamentos |
| 95 | `local pastaEquip(char, tipo)` | Pasta de um tipo de equipamento |
| 100 | `local atualizarRoupaBase(char)` | Esconde a roupa base se houver armadura/roupa |
| 113 | `Outfits.Remover(char, tipo)` | Tira um equipamento |
| 128 | `Outfits.Equipar(char, itemId)` | Veste um equipamento ("Armadura_07") |
| 162 | `Outfits.TemMalhas()` | As malhas foram importadas? |
| 167 | `Outfits.Aplicar(char, roupa, cores, materiais)` | Veste a roupa |
| 205 | `Outfits.AplicarRosto(char, visual, pele)` | Rosto 2D |
| 230 | `Outfits.TingirCabelo(char, cor)` | Pinta o cabelo do catálogo |
| 256 | `Outfits.CoresPelo(pelo, pele)` | Cores de orelhas/cauda |
| 266 | `Outfits.Recolorir(char, cores)` | Recolore sem recriar (prévia no cliente) |

### `RaceVisuals.lua`
| Linha | Função | O que faz |
|---|---|---|
| 36 | `RaceVisuals.AplicarPele(char, cor)` | Pinta o corpo |
| 49 | `local criarPeca(...)` | Peça soldada (orelha, chifre…) |
| 74 | `local chifre(pasta, head, lado, hs)` | Chifre do Meio-Dragão |
| 86 | `RaceVisuals.AplicarRaca(char, raca, pele, opcoes)` | Traços da raça + aura do elemento |

### `RostoPintado.lua`
| Linha | Função | O que faz |
|---|---|---|
| 42/51/55 | `local novo`, `canto`, `barra` | Construtores de UI |
| 64 | `local olho(pai, x, lado, e, cor)` | Um olho com íris, brilho e pálpebra |
| 116 | `RostoPintado.Aplicar(cabeca, visual, pele)` | Desenha o rosto (SurfaceGui) |
| 154 | `RostoPintado.Piscada(gui, fechamento)` | Fecha as pálpebras (0..1) |

### `RoletaUI.lua`
| Linha | Função | O que faz |
|---|---|---|
| 25–53 | `local criar`, `canto`, `borda`, `rotulo`, `botao` | Construtores de UI |
| 63 | `RoletaUI.Criar(pai, racaInicial, opcoes)` | Monta o painel e devolve o objeto |
| 138 | `obj.MostrarRaca(racaId)` | Atualiza a carta da raça |

---

## ServerStorage

### `Aventura.lua`
| Linha | Função | O que faz |
|---|---|---|
| 22 | `Aventura.Evento(player, tipo, dados)` | Dispara um evento de gameplay para `AoEvento` |
| 38 | `Aventura.Estado(player)` | Estado de execução (cria se não houver) |
| 60 | `Aventura.Perfil(player)` | Perfil carregado |
| 64 | `Aventura.Salvar(player)` | Pede para salvar (assíncrono) |
| 70 | `Aventura.Andar(player)` | Andar atual |
| 74 | `Aventura.Notificar(player, titulo, texto)` | Aviso no topo |
| 81 | `Aventura.CompletarPerfil(perfil)` | Migra/preenche o perfil v4 (rank, pontos, mochila, magias…) |
| 154 | `Aventura.Efetivos(perfil)` | Atributos efetivos |
| 169 | `Aventura.Mods(perfil)` | Modificadores % |
| 173 | `local fatorMembro(perfil, membro)` | 0 perdido, 0,85 madeira, 1 natural/ferro |
| 183 | `Aventura.Penalidades(perfil)` | Dano, movimento, correr, esquivar, duas mãos |
| 198 | `Aventura.Arma(perfil)` | Arma em uso (e o id) |
| 219 | `Aventura.AtualizarVelocidade(player)` | WalkSpeed e pulo pelo estado atual |
| 252 | `Aventura.AplicarStatus(player, cheio)` | Vida/mana máximas, mods, velocidade |
| 286 | `Aventura.Buff(player, nome)` | Valor do buff ativo |
| 296 | `Aventura.DarBuff(player, nome, valor, duracao)` | Aplica buff |
| 309 | `Aventura.QuebrarCarga(player, motivo)` | Cancela a carga de magia |
| 326 | `Aventura.Atordoar(player, segundos)` | Atordoa o jogador |
| 342 | `Aventura.Atordoado(player)` | Está atordoado? |
| 349 | `Aventura.MarcarCombate(player)` | Marca "em combate" |
| 354 | `Aventura.EmCombate(player)` | Lutou nos últimos 8 s? |
| 359 | `Aventura.Uso(player, atributo, peso)` | Registra uso (só na masmorra) |
| 367 | `Aventura.UsoMaestria(player, estilo, peso)` | Registra uso da maestria |
| 373 | `Aventura.GanharXP(player, xp)` | Reparte XP em atributos, maestrias e Excelia |
| 434 | `Aventura.RequisitosPromocao(perfil)` | Situação da promoção |
| 453 | `Aventura.Promover(player)` | Sobe de rank |
| 505 | `local pecasDoMembro(char, membro)` | Partes e peças presas a um membro |
| 528 | `local esconder(p, sim)` | Esconde/mostra guardando a transparência |
| 540 | `Aventura.AplicarVisualMembros(char, perfil)` | Some membros perdidos, pinta próteses |
| 566 | `Aventura.PerderMembro(player, membro)` | Perde um membro (aleatório se nil) |
| 602 | `Aventura.EstancarSangue(player)` | Para o sangramento |
| 616 | `Aventura.DanoNoJogador(player, dano, fonte)` | Aplica dano com todas as regras |
| 685 | `Aventura.MudarValis(player, delta)` | Soma/subtrai valis |
| 696 | `Aventura.EspacosBarra(perfil)` | 5 + extra da mochila |
| 702 | `Aventura.Barra(perfil)` | Consumíveis na barra, em ordem |
| 712 | `Aventura.DarItem(player, id, qtd)` | Soma/subtrai consumível |
| 721 | `Aventura.LimiteDrops(perfil)` | Limite por tipo de espólio |
| 726 | `Aventura.AdicionarPedra(player, tipo, nivel, qtd)` | Guarda pedra mágica |
| 734 | `Aventura.AdicionarDrop(player, id)` | Guarda espólio (false se cheio) |
| 745 | `Aventura.ValorMochila(perfil)` | Valor de venda da mochila |
| 761 | `Aventura.RegistrarAbate(player, especie)` | Bestiário + evento Abater |
| 782 | `local arredondar(t)` | Arredonda os valores de uma tabela |
| 790 | `Aventura.Publico(perfil)` | Estado mandado ao cliente |
| 839 | `Aventura.Sincronizar(player)` | Manda `Net.Estado` (debounce 0,15 s) |

Listas de callbacks: `Aventura.AoAbater`, `Aventura.AoPronto`, `Aventura.AoEvento`. Tabela `Aventura.Perfis`, função `Aventura.SalvarFn`, alias `Aventura.FatorMembro`.

### `Missoes.lua`
| Linha | Função | O que faz |
|---|---|---|
| 24 | `Missoes.Completar(perfil)` | Cria os campos, migra a missão antiga, limpa ativas inválidas |
| 54 | `local ctx(perfil)` | Contexto para `MissoesDados` |
| 61 | `local inv(perfil)` | Mochila para "Entregar" |
| 66 | `Missoes.Publico(perfil)` | Estado das missões para o cliente |
| 74 | `local contarSecundarias(perfil)` | Quantas secundárias ativas |
| 88 | `local estadoCumprido(perfil, o)` | Rank / Feito / Família já cumpridos? |
| 102 | `local avisarPronta(player, m)` | "Missão cumprida: fale com X" |
| 111 | `local revisar(player, perfil, m, ativa, avisar)` | Atualiza objetivos de estado; auto-entrega |
| 136 | `local avancar(o, tipo, d)` | Quanto um evento avança um objetivo |
| 194 | `Missoes.Evento(player, tipo, d)` | Aplica um evento a todas as ativas; Morte reseta as marcadas |
| 266 | `local iniciar(player, perfil, m)` | Cria a missão ativa (e rastreia se for a 1ª secundária) |
| 281 | `Missoes.Verificar(player, silencioso)` | Começa a história sem NPC; revisa estados |
| 306 | `Missoes.Aceitar(player, id, npc)` | Aceita (NPC certo, disponível, limite de 5) |
| 329 | `local equiparLivre(perfil, id)` | Magia no primeiro espaço livre |
| 343 | `local somarPontos(perfil, atributo, n, subiu)` | Soma pontos com aviso de letra |
| 355 | `Missoes.Recompensar(player, perfil, r)` | Aplica a recompensa e devolve o texto |
| 426 | `local consumirEntregas(perfil, m)` | Tira os itens de "Entregar" da mochila |
| 467 | `Missoes.Entregar(player, id, npc)` | Entrega, premia, recarga, aviso de capítulo |
| 518 | `Missoes.Abandonar(player, id)` | Abandona (não a história) |
| 536 | `Missoes.Rastrear(player, id)` | Escolhe a missão do rastreador |

### `NPCModelos.lua`
| Linha | Função | O que faz |
|---|---|---|
| 41 | `Construtor:peca(grupo, tamanho, cf, cor, material, nome)` | Peça do NPC com grupo `G` |
| 71/76/80 | `:cilindro`, `:disco`, `:bola` | Formas |
| 84 | `Construtor:luz(parte, cor, alcance, brilho)` | Luz |
| 95 | `Construtor:aro(...)` | Aro (auréola, monóculo) |
| 109 | `local lados(lado)` | "D"/"E" → ±1 |
| 114 | `local topoCabelo(B, cor)` | Base do cabelo |
| 121–565 | `PECAS.<Nome>(B, ...)` | Uma função por peça de visual: Cabelo, Careca, Barba, Bigode, TapaOlho, Cicatriz, OculosRosto, Monoculo, OculosProtecao, Fuligem, PenaOrelha, Elmo, Lenco, Capuz, Veu, ChapeuBruxa, ChapeuPluma, Cartola, Touca, Aureola, FaixaCabeca, Cinto, Couraca, Peitoral, Tabardo, Ombreiras, Braceletes, Luvas, Gravata, Saia, Manto, Avental, AventalCouro, Capa, CapaLonga, Colete, Casaco, Corpete, Faixa, Bolsa, Bandoleira, Manchas, Cachecol, Colar, Toalha, Grevas, Botas, EspadaCostas, PergaminhosCostas, Alaude, LivroFlutuante, PernaDePau, ProteseBraco, ProteseMao |
| 580–790 | `ITENS.<Nome>(B, g, F, cor)` | Objetos na mão: Martelo, Chave, Bengala, Lanca, Escudo, Prancheta, Pena, Cesta, CajadoLanterna, EspadaTreino, EspadaMithril, Orbe, Engrenagem, Frasco, Livro, Pergaminho, PedraMagica, Lupa, Pao, Faca, Caneca, Vela, Gema, EscudoEscamas, Coracao, Lanterna, CapaDobrada, Estandarte, ElmoMao |
| 822 | `local corPele(v)` | Índice/Color3 → cor da pele |
| 829 | `local etiqueta(cabeca, perfil, escala)` | Nome e título acima da cabeça |
| 877 | `NPCModelos.Construir(pai, cfPes, perfilId)` | Monta o NPC inteiro |
| 994 | `NPCModelos.AtualizarMapa(raiz)` | Troca os NPCs antigos do mapa |

### `MapGenerator.lua`
| Linha | Função | O que faz |
|---|---|---|
| 71–201 | `local pasta`, `peca`, `bloco`, `cunha`, `cilindro`, `esfera`, `dir`, `tangente`, `luz`, `placa`, `letreiro`, `marcador`, `prompt`, `fogo` | Construtores básicos (peças, luzes, placas, prompts, fogo) |
| 214–314 | `local poste`, `arvore`, `pinheiro`, `banco`, `barril`, `caixote`, `carroca`, `estandarte`, `estatua`, `npc` | Mobília da cidade e NPC antigo |
| 351 | `local casa(pai, cf, w, d, h, opcoes)` | Casa/prédio medieval |
| 467 | `local barraca(pai, cf, cor)` | Barraca do mercado |
| 489–645 | `local construirTerreno`, `construirRuas`, `construirMuralha`, `construirPraca` | Cidade: chão, ruas, muralha, praça |
| 709 | `local destino(nome, cf, titulo, msg)` | Ponto de chegada de teleporte |
| 720 | `local portal(pos, destino, texto, cor)` | Portal de teleporte |
| 747–840 | `local angSeg`, `pisoAnel`, `guardaCorpo`, `radial`, `escadaParede`, `salaEstar`, `vasoPlanta`, `balcaoHall` | Peças da torre |
| 904 | `local cavarTorre()` | Abre o espaço da torre no terreno |
| 973 | `local construirTorre()` | Torre inteira (saguão, balcões, escadas, lojas) |
| 1291–1566 | `local construirPredios`, `construirCasas`, `construirMercado`, `construirFamilias`, `construirArredores` | Resto da cidade |
| 1618 | `local clamp01(x)` | Limita a 0..1 |
| 1623 | `local campoCaverna(f, Labirintos)` | Campo de distâncias do andar (`EhSala`, `Bloco`, `Distancias`, `Solidez`, `Chao`, `Teto`, `Livre`) |
| 1734 | `local esculpirCaverna(...)` | Chão de terreno com grama |
| 1783/1789 | `local variar`, `detalhe` | Variação de cor; peça decorativa sem colisão |
| 1800 | `local construirEstrutura(A, f, tema, campo, r)` | Paredes, portais, colunas, ruínas, teto do andar |
| 2272–2463 | `local samambaia`, `cogumelos`, `cipo`, `raiz`, `cristais`, `particulas`, `feixeDeLuz`, `fosforo`, `acampamento`, `ossada`, `bau` | Detalhes da masmorra |
| 2489 | `local estilizar(raiz)` | Tudo em SmoothPlastic (menos Neon/Vidro) |
| 2504 | `local construirCaverna(A, f, tema)` | Um andar completo (portais, spawns, chefes, baús) |
| 2693 | `local construirMasmorra()` | Os 15 andares |
| 2715 | `local construirSalasCriacao()` | Salas de criação |
| 2759 | `local configurarIluminacao()` | Luz da cidade |
| 2793 | `MapGenerator.Gerar()` | Gera tudo (limpa o terreno antes) |

---

## ServerScriptService

### `PlayerData.server.lua`
| Linha | Função | O que faz |
|---|---|---|
| 32 | `local chave(player)` | "jogador_<UserId>" |
| 36 | `local avisarStore(erro)` | Aviso único de DataStore indisponível |
| 43 | `local completarPerfil(perfil)` | Preenche e migra o perfil; sorteia a 1ª raça |
| 83 | `local carregar(player)` | Lê do DataStore (3 tentativas) |
| 105 | `local salvar(player)` | Grava no DataStore |
| 121 | `local atualizarLeaderstats(player, perfil)` | Rank e Valis no placar |
| 151 | `local atualizarAtributos(player, perfil)` | Atributos no Player |
| 168 | `local criarCracha(char, perfil)` | Crachá acima da cabeça |
| 212 | `local corPele(perfil)` | Cor da pele |
| 216 | `local montarDescricao(perfil)` | HumanoidDescription (cores, cabelo, escala) |
| 239 | `local aplicarAparencia(char, perfil)` | Corpo, roupa, rosto, cabelo, raça, altura |
| 290 | `local aplicarStatus(char, perfil)` | Status, membros, crachá, `AoPronto` |
| 313 | `local pegarSala(player)` | Reserva uma sala de criação |
| 336 | `local posicionarNaSala(player, char, perfil)` | Põe o personagem no pedestal |
| 359 | `local aoNascer(player, char)` | Fluxo de nascimento (criação ou jogo; renasce na torre) |
| 398 | `local aoEntrar(player)` | Carrega o perfil e liga o nascimento |
| 458 | `local copiaPublica(perfil)` | Perfil para a tela de criação |
| 502 | `local cabeloValido(id)` | Asset é HairAccessory? (cache) |
| 514 | `local lerAparencia(perfil, dados)` | Valida e grava a aparência vinda do cliente |
| 616 | `local trocarRaca(player, perfil, raca)` | Aplica a raça sorteada |
| 715 | `local nomeValido(nome)` | Regras do nome |
| — | Handlers | `GetProfile`, `AtualizarPrevia`, `Girar`, `ResgatarCodigo`, `ProcessReceipt`, `CreateCharacter`; BindableFunction `GetPerfilServidor`; salvamento a cada 2 min e no `BindToClose` |

### `Combate.server.lua`
| Linha | Função | O que faz |
|---|---|---|
| 34 | `local pecaArma(...)` | Peça de arma em bloco |
| 68 | `local acharMalha(nome)` | Malha 3D em `MalhasArmas` |
| 85 | `local montarMalhas(visual)` | Arma com malhas 3D |
| 126 | `local montarVisual(visual)` | Arma (malhas ou blocos) por mão |
| 145 | `local equiparArma(player, char)` | Solda a arma, bainha, estado inicial guardado |
| 195 | `local definirBainha(char, sacar)` | Marca `ArmaSacada` e troca a solda no tempo da animação |
| 228 | `local parteMonstro(...)` | Peça do corpo do monstro |
| 247 | `local segmento(modelo, a, b, grossura, cor)` | Pata/antena entre dois pontos |
| 252 | `local criarFormiga(especie, info, cf, nivel, andar)` | Monta a formiga com juntas e barra de vida |
| 391 | `local proximoBloco(andar, de, para)` | BFS na grade: próximo bloco do caminho |
| 440 | `local temVisao(a, b)` | Raycast de visão |
| 446 | `local caminhoLivre(de, para)` | Spherecast da largura do corpo |
| 460 | `local efeitoTexto(pos, texto, cor)` | Texto flutuante |
| 464 | `local criarEspolio(pos, tipo, id, nivel, dono)` | Pedra ou espólio no chão |
| 503 | `local morrer(modelo)` | XP, abate, feito, espólios, queda, renascimento |
| 585 | `local ferirMonstro(modelo, dano, player, critico, estilo, forte)` | Aplica dano no monstro |
| 608 | `local queimar(modelo, q, player, estilo)` | Dano de queimadura por segundo |
| 623 | `local estadoMonstro(dados, estado)` | Muda o atributo `Estado` |
| 630 | `local atordoarMonstro(dados, s)` | Atordoa (chefes 45%), cancela o bote |
| 645 | `local empurrarMonstro(dados, dir, forca)` | Empurrão pelo tamanho |
| 657 | `local lentificarMonstro(dados, fracao, s)` | Lentidão |
| 663 | `local deFrente(root, pos, minimo)` | A posição está à frente? |
| 668 | `local personagemDe(player)` | (personagem, root) |
| 674 | `local resolverMordida(dados, alvo, pos)` | Parry / esquiva perfeita / dano |
| 709 | `local jogadoresNoAndar(andar)` | Jogadores vivos no andar |
| 724 | `local rodarIA(dados)` | Laço da IA |
| 869 | `local nascerMonstro(marcador)` | Cria o monstro num `SpawnMonstro` |
| 945 | `local vivo(player)` | (perfil, char, hum, root) se puder agir |
| 956 | `local danoDoGolpe(player, perfil, arma)` | (dano, crítico) |
| 976 | `local direcaoValida(v)` | Valida o vetor da mira |
| 987 | `local dispararProjetil(...)` | Flecha/orbe simulado no servidor |
| 1021 | `local livre(st)` | Sem clash, carga ou atordoamento |
| 1167 | `iniciarClash(player, perfil, arma, modelo, dados)` | Disputa de força |
| 1357 | `local danoMagia(player, perfil, m, mult)` | (dano, crítico) de magia |
| 1375 | `local monstrosPerto(pos, raio)` | Monstros no raio, por distância |
| 1393 | `local acertarMagia(...)` | Dano + queimadura/lentidão/atordoamento |
| 1411 | `local explodir(...)` | Dano em área com queda na borda |
| 1424 | `local projetilMagico(...)` | Projétil de magia (perfura, salta, largura) |
| 1516 | `local pontoMirado(root, alvoPos, plano, alcance)` | Ponto no chão onde a magia cai |
| 1526 | `local lancarMagia(player, mira, alvoPos)` | Lança a magia carregada (todos os tipos) |
| 1676 | `local avisar(player, titulo, texto)` | Aviso com limite de 1,5 s |
| — | Handlers | `Bainha`, `Atacar`, `Clash`, `Esquivar`, `Bloquear`, `Correr`, `Magia`, `UsarItem`, `Habilidade`; laço de coleta de espólios (0,25 s) |

### `Sobrevivencia.server.lua`
| Linha | Função | O que faz |
|---|---|---|
| 19 | `local aoMorrer(player)` | Perdas da morte na masmorra, evento Morte |
| 58 | `local aoNascer(player, char)` | Tira a regeneração padrão, liga a morte |
| 71 | `local aoEntrar(player)` | Liga o nascimento |
| 87 | `local tick(player, dt)` | Fome, cansaço, vida, mana, sangramento |
| — | Handler | `Explorar` (névoa do mapa) |

### `Comercio.server.lua`
| Linha | Função | O que faz |
|---|---|---|
| 15 | `local preco(perfil, valor)` | −10% na família Trevo |
| 22 | `local pagar(player, perfil, valor)` | Desconta valis ou devolve o que falta |
| 32 | `Acoes.Comprar` | Item, mochila, serviço ou prótese |
| 120 | `Acoes.VenderTudo` | Vende pedras e espólios |
| 131 | `Acoes.Bestiario` | Paga as espécies novas |
| 149/153/157 | `Acoes.AceitarMissao`, `EntregarMissao`, `AbandonarMissao` | Contratos do Bram (motor de missões) |
| 163 | `Acoes.EntrarFamilia` | Entra/troca de família (troca = 300 valis) |
| 182 | `Acoes.Promover` | Promoção de rank |
| 192 | `Acoes.Treinar` | Sessão com o Doran |
| 231 | `local letraParaMagia(perfil, m)` | Melhor letra entre os atributos da magia |
| 239 | `local equiparLivre(perfil, id)` | Magia no espaço livre |
| 253 | `Acoes.AprenderMagia` | Mestra Arcana |
| 279 | `Acoes.TrocarArma` | Mestre de Armas |
| 295 | `local filtroDom(perfil)` | Magias válidas para o Dom |
| 302 | `Acoes.GirarDom` | Gira a roleta do Dom |
| 326 | `Acoes.AceitarDom` | Fica com o Dom sorteado |
| 340 | `Net.Balcao.OnServerInvoke` | Valida, executa, dispara eventos, sincroniza e salva |

### `Missoes.server.lua`
| Linha | Função | O que faz |
|---|---|---|
| 33 | `local npcPerto(player, modelo)` | Id do NPC se o jogador estiver a até 24 studs |
| 59 | `Net.Missao.OnServerInvoke` | Aceitar / Entregar / Abandonar / Rastrear |
| — | Ligações | `AoEvento ← Missoes.Evento`; `AoPronto ← Completar + Verificar` |

### `WorldInteractions.server.lua`
| Linha | Função | O que faz |
|---|---|---|
| 27 | `local ligarPortal(portal)` | Teleporte ao tocar; muda `Andar`; evento Andar |
| 77 | `local montarDialogo(tipo, id)` | Texto do diálogo simples (NPC/Loja/Família antigos) |
| 120 | `local abrirBau(player, id)` | Grimório ou saque; recarga por jogador |
| 174 | `local ligarPrompt(pp)` | Altar, Pessoa, Baú, balcões, diálogo simples |
| 209 | `local verificar(obj)` | Liga portais e prompts novos |
| — | Handler | `AcaoConversa` (abre o balcão do NPC, a até 22 studs) |

### `MapBuilder.server.lua`
Sem funções: gera o mapa se `Workspace.Map` não existir.

---

## StarterPlayerScripts (cliente)

### `Controles.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 42 | `local pronto()` | (char, hum, root) se puder agir |
| 58 | `local pontoMira()` | Ponto do mundo sob o mouse |
| 75 | `local armaPronta(c)` | Saca se estiver guardada; pronta para golpear? |
| 84 | `local atacar()` | Vira para a mira e manda `Atacar` |
| 115/121 | `local setBloqueio(v)`, `setCorrida(v)` | Liga/desliga no servidor |
| 175 | `local esquivar()` | Rolamento (impulso + poeira) |
| 301 | `local textoFlutuante(pos, texto, cor, tamanho)` | Número/texto que sobe |
| 333 | `local neon(...)` | Peça brilhante temporária |
| 357 | `local efeitoGolpe(char, visual, dir, combo, finalizador)` | Rastro do corte no instante do impacto |
| 400 | `local efeitoProjetil(dados)` | Flecha/orbe visual |
| 447 | `local efeitoCura(char, cor)` | Brilho de cura |

### `CombateDinamico.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 27/37 | `local pronto()`, `tempoServidor()` | Pode agir? / relógio do servidor |
| 48–164 | `local neon`, `sumir`, `luz`, `emissor`, `estouro`, `som`, `somNoPonto`, `relampago`, `anel`, `esfera` | Peças de efeito visual e sonoro |
| 188 | `local tremer(intensidade, decai)` | Tremor da câmera |
| 194 | `local socoFov(delta, tempo)` | "Soco" de FOV |
| 201 | `local hitStop(segundos)` | Congela as animações por um instante |
| 227 | `local flashTom(tint, saturacao, tempo)` | Flash de cor |
| 245–273 | `local caixa`, `rotulo`, `canto`, `borda` | UI |
| 306 | `local atualizarEspacos()` | Barra de magias |
| 375 | `local pontoMira()` | Mira |
| 383 | `local soltar()` | Solta a magia carregada |
| 478 | `local apertarClash(_, estado)` | ESPAÇO no clash |
| 557 | `local corMagia(id)` | Cor da escola |
| 565–723 | `local projetil`, `explosao`, `areaMagia`, `pontoMagia`, `avancoMagia`, `correnteMagia` | Visuais por tipo de magia |
| 732 | `local iniciarAura(char, id)` | Aura enquanto carrega |
| 787 | `local encantarArma(char)` | Fogo na arma (Lâmina Flamejante) |
| 814 | `local buffMagia(d)` | Visual dos buffs |
| 834 | `local brilhoParry(monstro, duracao)` | Brilho do parry |

### `AnimacaoCombate.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 27 | `local prefixoDe(char, visual)` | Prefixo das animações do personagem |
| 34 | `local flechaEncaixada(char, velocidade)` | Flecha na corda até a soltura |
| 130 | `local ligar(char)` | Liga porte, guarda, estados e bainha de um personagem |
| — | Handler | `Efeito` → toca golpes, parry, rolamento, magia, clash, impacto |

### `AnimacaoMonstros.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 22 | `local registrar(modelo)` | Guarda as juntas da formiga |
| 87 | `local estrelas(f, ligar)` | Estrelas do atordoado |
| 114 | `local suave(motor, alvo, k)` | Aproxima o Transform da junta |

### `Aventura.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 40–99 | `local canto`, `borda`, `caixa`, `rotulo`, `botao`, `lista`, `padding` | UI |
| 125/141 | `local criarBarra`, `setBarra` | Barras do painel |
| 166 | `local montarBarra()` | Barra de itens |
| 221 | `local carregarMapa(andar)` | Explorado salvo → memória |
| 237 | `local revelar(andar, root)` | Revela 3 blocos pelos corredores |
| 275 | `local criarDesenhoMapa(pai, andar, cel)` | Desenho do mapa (mini e grande) |
| 335/342/373 | `local fecharJanela`, `abrirJanela`, `rerender` | Janelas |
| 385/389/402 | `local secao`, `linhaBarra`, `linhaTexto` | Conteúdo das janelas |
| 409 | `local renderFicha` | Ficha (C) |
| 474 | `local renderMochila` | Mochila (B) |
| 530 | `local renderMapa` | Mapa (M) |
| 549 | `local acao(status, nome, arg)` | Chama `Net.Balcao` e mostra o resultado |
| 562 | `local linhaProduto(...)` | Linha de produto com botão |
| 574 | `local renderLoja(id)` | Loja / oficina |
| 642/675 | `local renderAvaliadora`, `renderCatalogadora` | Balcões |
| 703–746 | `local ctxMissoes`, `hexCor`, `textoObjetivos`, `acaoMissao`, `cartaoMissao` | Apoio às missões |
| 774 | `local renderMissoes` | Bram |
| 843 | `local renderDiario` | Diário (J) |
| 953–974 | `local corHex`, `resumoMagia`, `linhaMagia` | Apoio às magias |
| 992 | `local renderGrimorio` | Grimório (K) |
| 1054 | `local renderMestraArcana` | Ysolde |
| 1098 | `local renderTreinador` | Doran |
| 1153 | `local renderDom` | Roleta do Dom |
| 1242 | `local alternar(nome, titulo, largura, render)` | Abre/fecha pela tecla |

### `Missoes.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 57 | `local cartao(ordem, cor, titulo, corpo)` | Cartão do rastreador |
| 111 | `local ctx()` | Contexto para `MissoesDados` |
| 118 | `local objetivos(m, ativa, inv)` | Objetivos (só o atual nas sequenciais) |
| 134 | `local textoMissao(m, ativa, inv)` | Objetivos ou "Pronta!" |
| 142 | `local redesenhar()` | Monta os cartões |
| 187 | `local assinatura()` | Detecta mudança para não redesenhar à toa |

### `DialogoNPC.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 31 | `local maiusculas(t)` | Maiúsculas com acento |
| 44/55/72 | `local novo`, `tween`, `bloco` | UI |
| 65 | `local atualizarEscala()` | Escala pela tela |
| 142 | `local obterControles()` | Controles do jogador (para travar) |
| 152/159 | `local bocaDe`, `registrarBoca` | Boca que mexe no retrato |
| 181 | `local montarRetrato(modelo, cor)` | Retrato do NPC (ViewportFrame) |
| 263/284/294/309 | `local digitar`, `esperar`, `falar`, `avancar` | Texto letra por letra |
| 322/341/351 | `local destacar`, `limparMenu`, `mostrarMenu` | Menu |
| 409–461 | `local ctxMissoes`, `missoesDoNpc`, `opcoesPrincipais`, `corCategoria`, `cabecalho`, `linhasObjetivos`, `mostrarSubmenu` | Missões no menu |
| 467 | `local menuMissoes()` | Submenu de missões |
| 493 | `local pedirMissao(acao, id)` | `Net.Missao` |
| 507 | `local escolherMissao(op)` | Entregar / nova / aceitar / em andamento |
| 554 | `escolher(i)` | Executa a opção do menu |
| 612 | `local teclado(_, estado, input)` | Teclas do diálogo |
| 648/678 | `local esconderMundo`, `mostrarMundo` | Esconde o que tapa o rosto |
| 701/752 | `local focarCamera`, `soltarCamera` | Câmera do diálogo |
| 763 | `fechar(rapido)` | Fecha |
| 799 | `local abrir(dados)` | Abre a conversa |

### `HUD.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 19/24 | `local canto`, `borda` | UI |
| 46 | `local aviso(titulo, texto)` | Fila de avisos no topo |
| 165 | `local fecharDialogo()` | Fecha o diálogo simples |
| — | Handlers | `Notify`, `Dialog`, `AbrirRoleta` |

### `CharacterCreation.client.lua`
| Linha | Função | O que faz |
|---|---|---|
| 32 | `local hexOu(v, padrao)` | Hex válido ou padrão |
| 66/78/91/112 | `local dadosAparencia`, `enviarPrevia`, `previaLocal`, `mudouCor` | Prévia local e no servidor |
| 137–262 | `local criar`, `canto`, `borda`, `rotulo`, `cabecalho`, `listaRolavel`, `grade`, `botaoOpcao`, `marcar`, `subtitulo`, `slider` | UI |
| 262 | `local editorCor(...)` | Editor de cor (`ed.Paleta`, `ed.Titulo`) |
| 365 | `local ajustarEscala()` | Escala pela tela |
| 401 | `local abrirAba(nome)` | Troca de aba (e câmera) |
| 473–530 | `local arred`, `faixaDe`, `campoCorpo`, `relativo`, `gradeEstilos` | Sliders e grades |
| 615–718 | `local textoTingir`, `corCanal`, `pintarCanais`, `trocarCanal`, `aparar` | Cabelo e vestes |
| 722 | `atualizarTudo()` | Atualiza a tela inteira |
| 808–868 | `local adicionarOpcaoCabelo`, `contarCabelos`, `mostrarPagina`, `buscar` | Catálogo de cabelos |
| 1008 | `local fechar()` | Fecha a criação |

### Outros scripts do cliente
| Arquivo | Funções |
|---|---|
| `LuzMasmorra.client.lua` | `efeito(classe)` cria/pega o efeito de luz; `animar(obj, alvo)` transição de 1,6 s; `aplicar(andar)` luz do tema; `verificar()` reage ao `Andar` |
| `NPCsVivos.client.lua` | `registrar(m)` guarda as peças por grupo; `procurar(raiz)` acha NPCs; `aproximar(atual, alvo, k)` suavização |
| `PiscarRostos.client.lua` | `registrar(gui)` agenda as piscadas de cada rosto |
| `RoupasVivas.client.lua` | `registrar(p)`, `remover(p)` peças `PecaBalanca`; `clamp1(x)` |


---

# 13 — Pipeline e ferramentas

Como o conteúdo é produzido (Blender), como os scripts chegam ao Studio e como testar.

## 1. Regra de ouro: limite de memória
Toda tarefa pesada (Blender, sincronização do `.rbxlx` de ~489 MB) roda por `blender/rodar_limitado.py`. Ele usa um Job Object do Windows com limite de memória e prioridade baixa: se passar do limite, só aquele processo é encerrado e a máquina segue normal.

```powershell
python blender/rodar_limitado.py --mb 6000 --log saida.txt -- <comando> [args...]
```

A máquina **não é desligada** ao fim das tarefas.

## 2. Scripts: de `src/` para o Studio

| Ferramenta | Quando usar | Como |
|---|---|---|
| `sincronizar_scripts.py` | **Padrão hoje.** Troca o código de cada script dentro do `.rbxlx` e insere os scripts novos, sem tocar no mapa assado | Com o Studio **fechado**: `python blender/rodar_limitado.py --mb 3500 -- python sincronizar_scripts.py` |
| `build_place.py` | Método antigo (lê o XML inteiro; pesado com 489 MB). Guarda backup em `DanMachi.rbxlx.bak` | `python build_place.py` (ou `--novo` para recriar sem o mapa) |

Passo a passo para testar uma mudança:
1. No Studio, fechar o local (Arquivo → Fechar local → Não salvar).
2. Rodar a sincronização.
3. Abrir `DanMachi.rbxlx` de novo (~60 s para carregar).
4. F5 (Play). Shift+F5 para parar.

> **Atenção (12/12):** a última sincronização, com os scripts de missões, foi **interrompida** no meio. O arquivo foi alterado às 20:34 de 11/12, então ela pode ter rodado inteira ou só em parte. Rode de novo antes de testar.

### Barra de comandos do Studio
- Enter só pula linha: para rodar, clique em **Correr**.
- `require()` na barra de comandos cria **outra cópia** do módulo. Por isso `Aventura.Perfil` volta nil ali; para inspecionar o jogo, use os atributos do personagem.

## 3. Mapa
- **Assar o mapa** (depois de mudar o `MapGenerator.lua`):
  1. no Studio, apagar `Workspace.Map`;
  2. rodar `require(game.ServerStorage.MapGenerator).Gerar()` na barra de comandos;
  3. salvar (Ctrl+S).
- `Gerar()` começa com `Terrain:Clear()`.
- O `MapBuilder` só gera no Play se não houver mapa salvo.
- **Labirintos:** `python ferramentas/gerar_labirintos.py` refaz os andares 2–15 em `Labirintos.lua` (o 1 é preservado). `--so 10-14` refaz só esses. Depois é preciso assar o mapa de novo.
- `ferramentas/caverna.lua`: versão antiga da caverna de terreno (não usada).

## 4. Animações de combate (Blender 4.5)

| Arquivo | Papel |
|---|---|
| `blender/anim_nucleo.py` | Núcleo: esqueleto R15 nos eixos do Roblox, IK de braço (3 partes com pulso, base v3) e perna, corrente cinética, interpolação, pausa de impacto, limite suave de alcance, giro grande da mão, apoio da mão esquerda em armas de duas mãos, geometria das armas (`VISUAIS`), bainhas (`BAINHAS`, `CAPAS`, `TIRAS`) |
| `blender/anim_golpes.py` | As chaves de cada animação (`ANIMS`): porte, guarda, golpes, bloqueio, parry, sacar/guardar, genéricas |
| `blender/animacoes_combate.py` | Monta o rig, **exporta** `AnimacoesDados.lua`, `ArmasVisuais.lua` e `BainhasArmas.lua`, e renderiza o vídeo |
| `blender/render_quadros.py` | Renderiza quadros escolhidos |

```powershell
python blender/rodar_limitado.py --mb 4000 -- "C:/Program Files/Blender Foundation/Blender 4.5/blender.exe" --background --python blender/animacoes_combate.py -- [--render] [--quadros a-b] [--rapido] [--pasta nome]
```

- 30 fps. O vídeo é montado com ffmpeg. Nas listas de concat do ffmpeg, use caminhos do Windows (`C:/...`), não `/c/...`.
- Vídeos: `blender/animacoes_por_arma_v2…v7.mp4`. O v7 (83 s) é o atual, com sacar e guardar.
- **Formato exportado:** por animação, `Fps`, `Duracao`, `Loop`, `Arma`, `Impacto` (segundos), `Troca` (sacar/guardar) e, por junta, quatérnios por quadro (Root também tem posição).

### Testes das animações (sem renderizar)

| Script | O que mede |
|---|---|
| `teste_qualidade.py` | Qualidade geral; compara com a base (`qualidade_refino8.txt`) |
| `teste_anim.py` | Alcance do IK, pés no chão, saltos entre quadros |
| `teste_rigido.py` | Braço rígido: saltos, folga mão/corpo, mão esquerda no cabo, cotovelo |
| `sonda_chaves.py -- Nome1,Nome2` | Quanto cada braço estica em cada chave (> 1,45 = fora do alcance) |
| `sonda_bainha.py` | Instante da troca mão ↔ bainha de cada sacar/guardar |
| `dbg.py`, `dbg2.py`, `dbg3.py`, `qa.sh`, pasta `qa*` | Depuração e grades de quadros de checagem |

## 5. Armas modeladas
- `blender/gerar_armas.py` + `blender/armas_lib.py` geram **60 modelos de cada tipo** (Espada, EspadaLarga, Adagas, Lança, Machado, Martelo, Maça, Escudo, Cajado), sorteando lâminas, guardas, cabos, pomos, gemas, runas e enfeites.
  - Opções: `--n 6`, `--so Espada,Maca`, `--sem-render`.
- Saídas:
  - `modelos/armas/<Tipo>_<lote>.obj` (10 por arquivo);
  - `src/ReplicatedStorage/ArmasMalhas.lua` (peças, cores, `Tipos`, `Apelidos`: `Espada` = `Espada_01`…);
  - pranchas em `modelos/previas/armas_<Tipo>.jpg`.
- `gerar_armas_v1.py`: primeira versão (11 armas, `modelos/DanMachiArmas.obj`).
- **Para o jogo usar:** importar os `.obj` em `ReplicatedStorage > MalhasArmas`, com Anchored ligado. ⬜ Ainda não importado: hoje o jogo usa as armas em blocos.

## 6. Roupas, rosto e raças
- `blender/gerar_malhas.py` gera as 6 roupas, orelhas e caudas das linhagens de Homem-Fera e as peças que balançam (`_B`).
- Saídas:
  - `modelos/DanMachiMalhas.obj`;
  - `src/ReplicatedStorage/MalhasManifest.lua` (posição, tamanho, canal de cor, pivô e amplitude);
  - prévias em `modelos/previas/*.png`.
- Importar em `ReplicatedStorage > Malhas`. O importador do Studio gira as malhas 180° em Y, então o manifesto compensa (`GiroY = π`).
- O rosto não usa mais malha: é 2D (`RostoPintado`).

## 7. Equipamentos vestíveis
- `blender/gerar_equipamentos.py` gera 60 modelos de cada: **Armadura, Roupa, Chapeu, Anel, Colar**.
- Saídas: `modelos/equipamentos/*.obj`, `src/ReplicatedStorage/EquipMalhas.lua`, pranchas `modelos/previas/equip_*.jpg`.
- Rodar um tipo por vez, com limite (pico de ~2,6 GB):

```powershell
python blender/rodar_limitado.py --mb 6000 --log modelos/previas/log.txt -- "<blender.exe>" -b --factory-startup -P blender/gerar_equipamentos.py -- --so Armadura
```

- No jogo: importar em `ReplicatedStorage > MalhasEquip`; depois `Outfits.Equipar(personagem, "Armadura_07")` e `Outfits.Remover(personagem, "Armadura")`. ⬜ Ainda não importado nem ligado a lojas/drops.

## 8. Publicação e dados
- **DataStore:** publicar o jogo e ligar *Configurações do jogo → Segurança → Enable Studio Access to API Services*. Sem isso, o progresso não é salvo.
- **Robux:** criar 3 Developer Products (1, 10, 30 giros) no Creator Hub e colar os IDs em `GameConfig.ProdutosGiros`.
- **Desempenho:** ~122.800 peças no mapa. Se pesar em servidor real, ligar `Workspace.StreamingEnabled` (raio ~600) ou reduzir os detalhes.

## 9. Referências e capturas
- `referencias/`: vídeos e imagens de referência de animação (`ref1–3`) e de guardas/bloqueios (`referencias/imagens/`).
- `capturas/` e `modelos/previas/`: capturas do mapa, da masmorra e das pranchas de armas e equipamentos.


---

# 14 — Pendências, bugs conhecidos e ideias para o futuro

Levantamento feito lendo o código em 12/12/2026.

## 1. Testar primeiro (código novo)
1. **Sincronizar de novo** com o Studio fechado. A última sincronização foi interrompida.
2. **Missões:** testar no Play:
   - H01 começa sozinha e o rastreador aparece;
   - falar com o Ilian entrega a H01;
   - o botão "Missão" aparece no diálogo;
   - diário (J), abandonar e seguir na tela;
   - um "Entregar" consome os itens;
   - morrer zera as missões "volte com vida";
   - contratos do Bram pelo balcão.
3. **Entrar na família** (H03): opção no diálogo do recrutador, taxa de troca.
4. **Sacar/guardar** com as outras armas, e outro jogador vendo a troca (multiplayer).
5. **Luta contra os chefes** (Rainha no andar 5, Guardião no 15): nunca testada no Play.

## 2. Bugs e lacunas conhecidos

| # | Problema | Efeito | Sugestão |
|---|---|---|---|
| 1 | O feito do rank E é "Centopeia Titânica", mas **esse monstro não existe** | Ninguém sai do rank E (D, C, B, A, S inalcançáveis) | Criar a Centopeia como chefe do andar 10, ou trocar o feito |
| 2 | Ranks C, B e A não têm feito | Promoção só por atributos | Definir chefes/feitos para eles |
| 3 | `Net.Balcao` **não confere a distância** do NPC no servidor (só a janela do cliente fecha a 20 studs) | Um exploit pode comprar, vender, treinar ou promover de qualquer lugar da cidade | Validar a distância do NPC certo, como em `Net.Missao` |
| 4 | Bônus da família **Ferro Rubro** (+8% contra chefes) não está no código | A família não dá nada | Aplicar em `danoDoGolpe`/`danoMagia` quando `info.Chefe` |
| 5 | Modificadores **Resistência a sangramento** e **Chance de mutilar** não fazem nada | Raças como Anão, Lobo, Amazona e Tigre têm vantagens "vazias" | Sangramento com duração/força pela resistência; mutilação de monstros (patas, mandíbulas) |
| 6 | `Aventura.Publico` não envia `Familia` | A prévia de mana no cliente ignora o desconto da Lua Prateada | Incluir `Familia` no estado |
| 7 | 5 das 6 **habilidades de classe** (Golpe Brutal, Muralha, Tiro Perfurante, Corte de Tendão, Lança de Fogo) não existem; F só mostra um aviso | Classes diferem só na arma e na magia inicial | Implementar cada uma na tecla F |
| 8 | **Técnicas** das maestrias são só nomes | A letra da maestria só dá bônus de dano | Liberar técnicas nas letras E/C/A/S |
| 9 | Ferraria, Armaduraria, Templo e as 6 lojas da Torre **só mostram o catálogo** | Valis têm poucos usos; armas novas só pelo Doran | Ligar armas e equipamentos com atributos às lojas |
| 10 | Malhas 3D de **armas** (540) e **equipamentos** (300) não foram importadas | O jogo usa armas em blocos; equipamentos não aparecem | Importar no Studio; escolher quais entram no jogo |
| 11 | Equipamentos não têm atributos | Mesmo importados, seriam só visuais | Definir defesa e modificadores por peça |
| 12 | Duas tabelas de próteses (`GameConfig.Proteses` sem uso, `Regras.Proteses` em uso) e duas fórmulas de derivados (`GameConfig.Derivados` na criação ≠ `Regras.Derivados` no jogo) | Vida, velocidade e mana mostradas na criação diferem das do jogo | Unificar em `Regras` |
| 13 | `GameConfig.NPCs[].Missao` e `NPCPerfis.Missao` são do sistema antigo | Textos de missões que não existem (ex.: "golens do Andar 4") ainda aparecem no diálogo simples e no Mural | Remover ou trocar pelos dados de `MissoesDados` |
| 14 | Tabela de raças do `README.md` desatualizada (Homem-Fera "9%") | Documento errado | Usar a de [02_PERSONAGEM.md](DOCUMENTACAO/02_PERSONAGEM.md) |
| 15 | Só **4 espécies** de monstro; dos andares 6 ao 15 há só formigas | Os temas Floresta e Cristal não têm monstros próprios | Ver ideias abaixo |
| 16 | Chefes são formigas grandes, sem ataques especiais | Lutas de chefe repetitivas | Fases e golpes telegrafados |
| 17 | O **dano corpo a corpo sai no clique**, não no impacto da animação | Pequena dessincronia visual | Decisão do usuário (em aberto desde 11/12) |
| 18 | Magias não exigem o cajado na mão | Guerreiro lança Bola de Fogo de espada | Decisão de design (em aberto) |
| 19 | Lança e Martelo usam animações de outras armas; Arco tem 1 golpe; Punhos sem guarda | Menos variedade | Animações próprias |
| 20 | Para voltar à cidade é preciso subir andar por andar | Andares fundos ficam cansativos | Atalhos (portal no andar 5/10 depois do chefe, pergaminho de retorno) |
| 21 | DataStore só funciona com o jogo publicado; IDs de Robux = 0 | Progresso não salva no Studio; compra desativada | Publicar; criar os produtos |
| 22 | `perfil.Inventario` é gravado, mas nunca lido | Campo morto | Usar no sistema de equipamentos ou remover |
| 23 | Sem controles para **celular/console** (só teclado e mouse) | Boa parte do público do Roblox não consegue jogar | Botões de toque e gamepad |
| 24 | Sem **grupo (party)** | O XP já é dividido por dano, mas não há convite, marcação nem bônus | Sistema de grupo |
| 25 | Nenhuma zona fora da muralha | A estrada e os lobos do Portão Sul só existem em texto | Zona exterior |
| 26 | Mapa com ~122 mil peças sem `StreamingEnabled` | Pode pesar em celular/servidor real | Testar com streaming |

## 3. Ideias para o futuro

### Curto prazo (completa o que existe)
- **Centopeia Titânica** como chefe do andar 10 (destrava o rank D) + bestiário.
- **Marcador de missão:** seta/ícone sobre o NPC que tem missão e destino no minimapa.
- **Lojas de armas e armaduras** de verdade:
  - as 13 armas e uma seleção das 540 malhas, com atributos e preço;
  - **forja do Hagan** com espólios (mandíbulas, carapaças) como material.
- **Equipamentos com atributos:** armadura (redução), chapéu/elmo, anel e colar (modificadores %), com espaços na ficha.
- **Controles de toque e gamepad**.
- Validar a distância nos balcões (segurança).

### Médio prazo (mais conteúdo)
- **Monstros por tema:**
  - **Floresta (5–9):** lobo-espinho, aranha de musgo, planta carnívora (fica parada e morde quem passa), enxame de vaga-lumes;
  - **Cristal (10–14):** golem de cristal (lento, bloqueia golpes de frente), morcego de quartzo (voa, ataca em mergulho), slime de mana (absorve magia);
  - **Covil (15):** guardas de basalto, filhotes do Guardião.
- **Chefes com fases:**
  - Rainha: invoca operárias, investida com aviso no chão;
  - Centopeia: varredura em arco, escava e reaparece;
  - Guardião: golpes em área no chão, fase 2 com o coração exposto.
- **Técnicas** das maestrias (E, C, A, S) e as **habilidades de classe** na tecla F.
- **Famílias vivas:**
  - sede com baú compartilhado e quadro de missões da família;
  - ranking semanal entre famílias;
  - **missões de família** (ex.: Aurora explora andares, Ferro Rubro caça chefes).
- **Sistema de grupo:** convite, barra de vida dos aliados, XP compartilhado, cura em grupo.
- **Alquimia:** Nym transforma pedras e espólios em poções melhores.
- **Atalhos de retorno:** portal liberado depois de cada chefe; "Pergaminho de Teleporte" (já está no catálogo da Biblioteca).
- **Zona exterior:** estrada do Portão Sul, lobos, acampamento de bandidos (missões "Estrada Segura" e "Escolta").

### Longo prazo (expansão)
- **Andares 16+ e Capítulo 7.** O Bram já diz: "a masmorra não acaba, ela só muda de ideia".
- **Masmorra que muda:**
  - layouts procedurais semanais nos andares já vencidos (o GDD prevê começar à mão e passar a procedural);
  - eventos de "maré de monstros".
- **Chefes mundiais e eventos** do servidor (a ninhada sobe à cidade).
- **Conquistas e títulos** no crachá (ex.: "Regicida", "Lenda de Lumora").
- **Casa do jogador** ou quarto na hospedaria com baú pessoal.
- **Música e som ambiente** por área (cidade, cada tema da masmorra, chefes).
- **Duelos amistosos** na arena da Guilda (PvP opcional).
- **Monetização sem pagar para ganhar:** giros de raça (já existe), cosméticos de roupa/aura, passe de temporada com recompensas visuais.

## 4. Decisões que dependem do usuário
1. O dano corpo a corpo espera o impacto da animação ou fica no clique?
2. Magias pedem o cajado na mão, ou qualquer arma serve?
3. Como resolver o feito do rank E: criar a Centopeia ou trocar o feito?
4. Quais das 540 armas e 300 equipamentos entram no jogo, e onde (lojas, baús, chefes)?
5. Validar a masmorra estilizada (SmoothPlastic, pedra clara) e os andares 10–14 refeitos.


---

