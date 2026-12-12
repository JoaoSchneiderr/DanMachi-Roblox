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
| 14 | Tabela de raças do `README.md` desatualizada (Homem-Fera "9%") | Documento errado | Usar a de [02_PERSONAGEM.md](02_PERSONAGEM.md) |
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
