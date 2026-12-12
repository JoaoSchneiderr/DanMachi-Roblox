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
