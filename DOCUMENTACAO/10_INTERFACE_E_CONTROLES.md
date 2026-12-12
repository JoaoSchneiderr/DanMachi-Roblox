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
| Diário de Missões | J | Ver [08_MISSOES.md](08_MISSOES.md) |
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
- Ver [02_PERSONAGEM.md](02_PERSONAGEM.md).
- `RoletaUI.Criar(pai, raça inicial, opções)` monta o painel do gacha:
  - carta da raça atual;
  - roleta animada;
  - giros restantes e garantia;
  - campo de código;
  - botões de Robux.
- É usada na criação e no Altar do Destino.
