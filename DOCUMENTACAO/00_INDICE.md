# Documentação completa — DanMachi RPG (Roblox)

Versão de 11/12/2026. Feita lendo todo o código de `src/`, os scripts do Blender e as ferramentas do projeto.
Ela descreve **o que existe hoje**. O que ainda falta ou está quebrado fica em [14_PENDENCIAS_E_FUTURO.md](14_PENDENCIAS_E_FUTURO.md).

## O jogo em uma frase
RPG de ação para Roblox, com mundo original inspirado em DanMachi. O jogador sorteia uma raça, cria o personagem e desce a masmorra de 15 andares sob a Torre do Labirinto, na Cidade de Lumora. Ele fica mais forte pelo que **usa** na luta (atributos com letras F→S), sobe de rank vencendo chefes e segue uma história em 6 capítulos.

## Mapa da documentação

| Arquivo | Assunto |
|---|---|
| [01_MUNDO.md](01_MUNDO.md) | Premissa, Cidade de Lumora, Torre do Labirinto, masmorra, iluminação |
| [02_PERSONAGEM.md](02_PERSONAGEM.md) | Criação de personagem, raças (gacha), classes, sinergias, aparência, códigos, Robux |
| [03_PROGRESSAO.md](03_PROGRESSAO.md) | Atributos e letras, ranks, promoção, treino pelo uso, Excelia, maestrias, técnicas, treino com o Doran |
| [04_COMBATE.md](04_COMBATE.md) | Armas, fórmula de dano, combo, finalizador, bloqueio, parry, esquiva, clash, sacar e guardar a arma |
| [05_MAGIA.md](05_MAGIA.md) | As 16 magias, carga, mana, Dom (roleta), grimórios, Mestra Arcana, habilidade do Clérigo |
| [06_MASMORRA_E_MONSTROS.md](06_MASMORRA_E_MONSTROS.md) | 15 andares, labirintos, monstros, IA, chefes, pedras, espólios, baús |
| [07_SOBREVIVENCIA_E_ECONOMIA.md](07_SOBREVIVENCIA_E_ECONOMIA.md) | Fome, cansaço, regeneração, sangramento, membros e próteses, morte, itens, mochilas, lojas, famílias |
| [08_MISSOES.md](08_MISSOES.md) | Sistema de missões, história (28 missões, 6 capítulos) e 32 secundárias |
| [09_NPCS_E_DIALOGO.md](09_NPCS_E_DIALOGO.md) | Os 25 NPCs + recrutadores, diálogo estilo Persona, NPCs "vivos" |
| [10_INTERFACE_E_CONTROLES.md](10_INTERFACE_E_CONTROLES.md) | Todas as teclas, HUD, janelas (C, B, M, J, K), balcões, rastreador, avisos |
| [11_ARQUITETURA.md](11_ARQUITETURA.md) | Onde fica cada script, fluxo cliente/servidor, remotes, atributos, formato do perfil salvo |
| [12_REFERENCIA_DE_FUNCOES.md](12_REFERENCIA_DE_FUNCOES.md) | Todas as funções de todos os scripts, arquivo por arquivo |
| [13_PIPELINE_E_FERRAMENTAS.md](13_PIPELINE_E_FERRAMENTAS.md) | Blender (animações, armas, roupas, equipamentos), build, sincronização, testes |
| [14_PENDENCIAS_E_FUTURO.md](14_PENDENCIAS_E_FUTURO.md) | Bugs conhecidos, o que não foi implementado, ideias para o futuro |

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
- 🟡 **Sistema de missões novo** (história + secundárias, diário J, rastreador, missões no diálogo) e **entrar em família**: código escrito hoje, ainda **não testado no Studio**. A sincronização com o `DanMachi.rbxlx` foi interrompida no meio. Antes de testar, rode a sincronização de novo com o Studio fechado (ver [13_PIPELINE_E_FERRAMENTAS.md](13_PIPELINE_E_FERRAMENTAS.md)).
