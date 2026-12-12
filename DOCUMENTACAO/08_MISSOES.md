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

Funções do motor no servidor: [12_REFERENCIA_DE_FUNCOES.md](12_REFERENCIA_DE_FUNCOES.md) (seção `Missoes.lua`).
