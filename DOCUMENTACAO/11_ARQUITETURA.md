# 11 — Arquitetura técnica

## 1. Onde fica cada script
Os arquivos ficam em `src/`, numa pasta com o nome do serviço do Roblox. O arquivo `DanMachi.rbxlx` tem uma cópia de todos (ver sincronização em [13_PIPELINE_E_FERRAMENTAS.md](13_PIPELINE_E_FERRAMENTAS.md)).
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
