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
