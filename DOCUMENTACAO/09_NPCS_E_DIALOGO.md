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
- "Missões que oferece" segue `MissoesDados` (quem **dá** a missão; a lista de quem recebe está em [08_MISSOES.md](08_MISSOES.md)).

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
   - **Missão / Missão (nova) / Missão (entregar)**: só aparece se o NPC tiver missão para o jogador. Fluxo em [08_MISSOES.md](08_MISSOES.md).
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
