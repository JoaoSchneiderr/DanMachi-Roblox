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
Sem funções: no servidor cria a pasta `Remotes` e cada remote; no cliente espera por eles. Lista em [11_ARQUITETURA.md](11_ARQUITETURA.md#4-remotes-netlua).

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
