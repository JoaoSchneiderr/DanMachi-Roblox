# 05 — Magia

Scripts: `Regras.lua` (magias), `Combate.server.lua` (`lancarMagia`, `Net.Magia`), `CombateDinamico.client.lua` (teclas, medidor de carga, visuais), `Comercio.server.lua` (aprender, Dom), `Aventura.client.lua` (grimório K, Mestra Arcana, roleta do Dom).

**Qualquer classe pode aprender qualquer magia.** Algumas exigem um tipo de arma na mão.

## 1. Como lançar ✅
- 4 espaços de magia nas teclas **R, T, G e X**.
- **Segurar** a tecla carrega; **soltar** lança.
  - Toque rápido: a magia sai assim que a carga mínima termina.
  - Segurar além da carga máxima + 2,5 s: a magia escapa sozinha.
- Enquanto carrega:
  - o personagem fica **parado**, mirando o mouse;
  - toma **+25% de dano**;
  - um golpe de 8% da vida quebra a concentração;
  - rolar (Q) cancela.
- O medidor de carga e as recargas aparecem na barra de magias do HUD.

### Carga, força e mana

```
carga (0..1) = (segundos segurados − CargaMin) / (CargaMax − CargaMin)
força       = 1 + carga × (MultMax − 1)
mana gasta  = Mana × (1 + carga × (ManaMax − 1))      (−15% na família Lua Prateada)
```

- Se a mana acabar no meio, a magia sai com a carga que a mana restante paga.
- Dano de magia: `Dano × (1 + média dos atributos da magia / 50) × (1 + maestria da escola / 1500) × (1 + mod de dano mágico) × penalidade de braço × força`, com crítico (×1,75) e variação de 0,92 a 1,08.
- **Explosões:** quem está no centro toma 100%; na borda, 60%. Explosões de área e de ponto empurram os monstros.
- Cada lançamento treina Magia (0,6 + carga), os outros atributos da magia (0,4) e a maestria da escola (4 + 8 × carga).

## 2. Escolas
Fogo, Raio, Gelo, Vento, Terra, Luz e Sombra. Cada uma treina a maestria "Magia de <escola>" e tem uma cor própria nos efeitos.

## 3. As 16 magias (`Regras.Magias`)

| Magia | Escola | Tipo | Raridade | Exige | Escala com | Dano | Mana (mín–máx) | Carga (s) | Recarga | Efeito |
|---|---|---|---|---|---|---|---|---|---|---|
| Bola de Fogo | Fogo | Projétil | Comum | — | Magia | 16 | 8–21 | 0,25–1,6 | 0,8 | Explode (raio 4→10) e queima 3/s por 3 s |
| Flecha Elétrica | Raio | Flecha | Comum | Arco | Des+Mag | 13 | 7–17 | 0,3–1,4 | 0,9 | Salta para 1→4 inimigos próximos (18 studs) |
| Lança de Gelo | Gelo | Projétil | Comum | — | Magia | 14 | 7–15 | 0,25–1,4 | 0,8 | Lentidão de 40% por 3 s (mais com carga) |
| Força do Touro | Terra | Buff | Comum | — | For+Mag | — | 10–20 | 0,4–1,8 | 4 | +20% de dano físico (× força) por 12 s (× 1 + carga) |
| Pele de Pedra | Terra | Buff | Incomum | — | Res+Mag | — | 12–24 | 0,5–2,0 | 6 | −15% de dano recebido (× força, no máx. 40%) por 10 s+ |
| Lâmina Flamejante | Fogo | Encantar | Incomum | Arma corpo a corpo | For+Mag | 5 | 12–24 | 0,5–1,8 | 5 | Por 14 s+, cada golpe causa dano extra e queima |
| Luz Curativa | Luz | Cura | Incomum | — | Magia | — | 14–30 | 0,5–2,2 | 4 | Cura 15% (× força × maestria) de todos num raio de 10→22, estanca sangramento |
| Flecha de Luz | Luz | Flecha | Incomum | Arco | Des+Mag | 15 | 9–21 | 0,35–1,6 | 1 | Atravessa todos os inimigos da linha |
| Lâmina do Vento | Vento | Projétil | Raro | Arma corpo a corpo | For+Mag | 18 | 10–24 | 0,3–1,5 | 1,2 | Corte largo (6→12) que atravessa inimigos, alcance 70 |
| Relâmpago | Raio | Raio | Raro | — | Magia | 22 | 14–33 | 0,5–2,0 | 2 | Cai onde mira (raio 5→10) e atordoa 0,5→1,4 s |
| Nova de Gelo | Gelo | Área | Raro | — | Magia | 15 | 16–35 | 0,6–2,0 | 3 | Explosão em volta (9→18) com lentidão de 50% |
| Passo Sombrio | Sombra | Avanço | Raro | — | Agi+Mag | 14 | 10–20 | 0,2–1,2 | 2,5 | Teleporta 14→30 studs à frente, cortando quem estava no caminho; 0,35 s invulnerável |
| Terremoto | Terra | Área | Épico | — | For+Mag | 24 | 20–44 | 0,8–2,4 | 6 | Racha o chão (10→20) e atordoa 0,8→2 s |
| Explosão | Fogo | Ponto | Épico | — | Magia | 34 | 24–57 | 1,0–3,0 | 5 | Explosão enorme onde mira (8→18), queima 5/s |
| Tempestade | Raio | Raio | Lendário | — | Magia | 20 | 30–66 | 1,2–3,2 | 10 | 4→10 raios espalhados (16 studs) na área mirada |
| Julgamento Solar | Luz | Ponto | Lendário | — | Magia | 46 | 32–70 | 1,5–3,5 | 12 | Coluna de luz que cai do teto (7→14) |

Os pares "a→b" vão do valor sem carga ao valor com carga máxima.

### Tipos de magia
- **Projétil / Flecha:** voa na direção da mira. Flecha exige arco; Perfura atravessa; Saltos pula para monstros próximos.
- **Área:** explode em volta do jogador.
- **Ponto / Raio:** cai no ponto mirado (até o alcance), com 0,6 s (ponto) ou 0,35 s (raio) de aviso.
- **Buff:** efeito no próprio jogador por um tempo.
- **Encantar:** dá efeito à arma corpo a corpo.
- **Cura:** cura todos os jogadores no raio.
- **Avanço:** teleporte curto que corta no caminho.

## 4. Como conseguir magias
1. **Magia da classe** (já começa sabendo):

| Classe | Magia inicial |
|---|---|
| Guerreiro | Força do Touro |
| Cavaleiro | Pele de Pedra |
| Arqueiro | Flecha Elétrica |
| Ladino | Passo Sombrio |
| Mago | Bola de Fogo |
| Clérigo | Luz Curativa |

2. **Dom** (roleta, ver abaixo).
3. **Ysolde, a Mestra Arcana** (campo de treino da Guilda). Ela ensina se o melhor atributo da magia tiver a letra mínima:

| Raridade | Letra mínima | Preço |
|---|---|---|
| Comum | F | 150 |
| Incomum | E | 400 |
| Raro | D | 1.200 |
| Épico | C | 3.500 |
| Lendário | — | Não ensina ("só o destino concede") |

4. **Grimórios nos baús:** chance de 6% + 0,6% por andar de achar uma magia que o jogador ainda não tem. Quanto mais fundo, mais raras (inclusive lendárias).
5. **Missões:** H21 dá a Lança de Gelo. Magia já conhecida vira +30 de Excelia.

Magia nova vai para o primeiro espaço livre. O **grimório (K)** troca o que fica em cada tecla.

## 5. Roleta do Dom ✅
Todo aventureiro tem um **Dom**: uma magia sorteada que carrega desde o começo.

| Regra | Valor |
|---|---|
| Giros iniciais | 3 (missões H17 e H28 dão +1 cada) |
| Pesos | Comum 50, Incomum 28, Raro 15, Épico 5,5, Lendário 1,5 |
| Garantia | Depois de 11 giros sem Raro, o 12º é Raro ou melhor |
| Filtro | Só magias que o jogador não conhece e que a arma atual permite |

- O último giro fica valendo. O jogador pode "Ficar com este Dom" antes de acabar os giros.
- Depois de aceito, o Dom vai para o grimório e não muda mais.
- A janela do Dom abre sozinha na primeira vez que o jogador está na cidade sem Dom. Enquanto não houver Dom, a tecla **K** abre a roleta em vez do grimório (`renderDom`).

## 6. Habilidade do Clérigo (F) ✅
- 18 de mana (−15% Lua Prateada), recarga de 8 s.
- Cura **25% da vida** de todos os jogadores num raio de 18 studs e estanca o sangramento.
- Treina Magia e a maestria Magia de Luz.
- Nas outras classes, F mostra qual técnica a maestria vai liberar (técnicas ainda não existem).
