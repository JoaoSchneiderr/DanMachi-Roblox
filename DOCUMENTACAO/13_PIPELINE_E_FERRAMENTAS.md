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
