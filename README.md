# Cappe in Miami Web — v118 (menu traduzido: "Controles" nos 12 idiomas)

Base: v117 em `~/workspace/cappe-v117/Cappe-in-MiamiWeb/` (não alterada).
Trabalho: `~/workspace/cappe-v118/Cappe-in-MiamiWeb/`.

## Auditoria do menu e do HUD (v117)

Auditoria por código: todos os 250 nós de texto do `index.html` e todos os
literais `tx()`/`tr()` do `index.html` + `js/*.js` foram checados contra o
dicionário (`T` + `MSG` + `PREFIX` + `I18N_EXTRA`).

| Achado | Evidência | Ação |
|---|---|---|
| Rótulo "Controles" do `summary` só em pt-BR (item 2 do "fica para a v118") | `index.html:252` `<summary>Controles</summary>`; a chave `"Controles"` não existia em `T` nem nos extras | **Corrigido:** chave nova em `T` (5 colunas) + nos 7 idiomas extras; o MutationObserver já traduz o nó de texto, sem JS novo |
| Títulos dentro dos controles recolhidos também só em pt-BR | `"Controles (1 Jogador)"` e `"Multiplayer Local (2 Jogadores)"` (`index.html:253,262`) sem chave; o segundo diferia só na capitalização da chave existente `"Multiplayer local (2 jogadores)"`, que o dicionário casa por igualdade exata | **Corrigido:** duas chaves novas nos 12 idiomas |
| Botões do menu principal sem tradução | `"Jogar Solo"` (`id="jogar"`, botão primário da v117) e `"Multiplayer Local"` (`id="multiBtn"`) sem chave em nenhum idioma | **Corrigido:** duas chaves novas nos 12 idiomas |
| Texto da tela de loading só em pt-BR | `index.html:234` `<p class="load-txt">Carregando…</p>` sem chave | **Corrigido:** chave `"Carregando…"` nos 12 idiomas |
| Dica do menu só em pt-BR | `"Para guardar seu progresso, abra Perfil & Coleção → Dados → Exportar save."` (`index.html`, seção do menu) sem chave | **Corrigido:** chave nova nos 12 idiomas |
| Fragmentos da lista de controles só em pt-BR | `"Toque"`, `": joystick esquerdo move · direito mira e atira · botões na tela"`, `": trocar entre as duas armas ·"` e `"Câmera segue o ponto médio dos dois jogadores vivos"` (sem ponto; a versão com ponto já existia) sem chave | **Corrigido:** 4 chaves novas nos 12 idiomas (fragmentos já são padrão no dicionário desde a v110) |
| Botão COMPRAR da loja sem tradução | `js/exp-shop.js:282,303`: `buy.textContent = 'COMPRAR'` e `tr('COMPRAR')` — a chave não existia, então `tr()` devolvia o pt-BR em todos os idiomas | **Corrigido:** chave `"COMPRAR"` nos 12 idiomas; a loja já chamava `tr()`, sem mudança de código |
| Resto do menu/HUD já traduzido (verificado, sem mudança) | Todos os demais literais `tx()`/`tr()` têm chave; botões "Modo História", "História", "Perfil & Coleção", "Opções", "Como jogar", tagline e dicas já estão em `T` | Nenhuma |
| Estilo dos botões e contraste já estavam consistentes (verificado, sem mudança) | Primário (`.btn-primary`), secundários (`.sec`) e Multiplayer (`.multi-btn`) mantêm o padrão da v117; `.dica` .92 / `.rodape` .95; loading com fundo escuro e texto ciano; `summary` com `:hover` e `focus-visible` | Nenhuma — nenhum redesenho |

Ficaram de fora desta rodada (não são rótulos do menu/loading; ver "O que fica para a v119"): os rótulos da tela Opções (~60 textos, ex. "Antialiasing (suavização)", "Escala de renderização", "Controles de toque") e as descrições do códex da História (ex. "Um apagão sincronizado deixou bairros inteiros…"), que nunca tiveram chave. Nomes próprios ("Cappe-in-Miami", "Miami · 1996", "Iara Vale"), nomes de teclas ("Shift", "E", "Q", "ESC") e o selo "Web v118" não são traduzidos de propósito.

## O que mudou

### 1. Dicionário: 12 chaves novas nos 12 idiomas
- **Em `T` (`js/exp-i18n.js`, bloco `[v118]`, 5 colunas en/es/fr/de/it):** `"Controles"`, `"Controles (1 Jogador)"`, `"Multiplayer Local (2 Jogadores)"`, `"Jogar Solo"`, `"Multiplayer Local"`, `"Carregando…"`, `"Para guardar seu progresso, abra Perfil & Coleção → Dados → Exportar save."`, `"Câmera segue o ponto médio dos dois jogadores vivos"`, `": joystick esquerdo move · direito mira e atira · botões na tela"`, `"Toque"`, `": trocar entre as duas armas ·"`, `"COMPRAR"`.
- **Nos extras (`js/exp-i18n-extra5.js`, bloco `[v118]` ao fim de cada idioma, ru/ja/zh/tr/pl/nl/ko):** as mesmas 12 chaves. Ex.: "Controles" → Controls / Controles / Contrôles / Steuerung / Controlli / Управление / 操作方法 / 操作 / Kontroller / Sterowanie / Besturing / 조작법. O `es` de "Controles" é "Controles" (igual ao pt-BR por coincidência, não fallback — o teste confere isso).
- **Sem JS novo:** o `MutationObserver` de `exp-i18n.js` já traduz nós de texto criados e estáticos; o `summary`, os botões e o "Carregando…" passam por ele, e a loja já chamava `tr('COMPRAR')`. O fallback para pt-BR (chave sem tradução usa pt, não inglês) continua intacto.

### 2. Versão
- Menu, README, `/api/health` e cache do SW em v118; pins de versão dos testes antigos atualizados de v117 → v118 (só as asserções de versão; os marcadores de código `[v117]` e os textos "PASS v117" dos testes antigos não foram tocados, como nas rodadas anteriores).

Nada de história Sinal de Maré, mapas, objetivos, dificuldade (dano/HP/velocidade/spawns), balanceamento ou saves mudou. O nome do jogo continua **Cappe in Miami**.

## Arquivos alterados

- `js/exp-i18n.js` — bloco `[v118]` em `T`: 12 chaves novas (5 colunas).
- `js/exp-i18n-extra5.js` — bloco `[v118]` ao fim de cada um dos 7 idiomas extras: as mesmas 12 chaves.
- `index.html`, `README.md`, `server/server.js`, `sw.js` — só o bump de versão (selo "Web v118", título do README, `version:'v118'`, cache `cappe-v118.0`).
- `tests/v118-regression.cjs` — novo (ver Testes).
- Demais `tests/*.cjs` — pins de versão v117 → v118 (só asserções de versão; o `tests/v117-regression.cjs` teve os pins atualizados como os demais e continua na suíte).

## Testes — todos passaram

- `node --check` em todos os JS (`js/*.js`, `server/server.js`, `iniciar-web.cjs`, `sw.js`, `tests/*.cjs` — 46 arquivos) e nos 4 blocos `<script>` embutidos de `index.html` — sem erro.
- **Suíte completa: 20/20 arquivos de teste** (19 anteriores + novo `tests/v118-regression.cjs`), na cópia de trabalho:
  - `v118-regression.cjs`: pins v118; i18n (as 12 chaves existem em `T` com 5 colunas não vazias e nos 7 idiomas extras; "Controles" traduzido nos 12 idiomas; summary usa o rótulo; fallback pt-BR intacto; loja usa `tr('COMPRAR')`); v117 ainda vale (hierarquia, botão primário, loading, contraste, menu-fade, painel de morte, focus-visible); v116 ainda vale (TROCAR, treino, checkpoint, barra, recarga, roleta); smoke do servidor.
  - Durante a rodada, o teste v118 falhou duas vezes antes de passar: a lista de chaves do teste tinha um erro de digitação ("mira e atirar" em vez de "mira e atira", o texto real do HTML) e a checagem "traduzido ≠ pt-BR" não levava em conta que o `es` de "Controles" é legitimamente "Controles" — os dois foram corrigidos no teste, não no jogo.
  - O `tests/v117-regression.cjs` falhou na primeira passada porque seus pins ainda diziam v117; recebeu a mesma atualização de pins dos demais testes (só asserções de versão) e voltou a passar — o padrão das rodadas anteriores.
  - O teste `i18n-v106-regression.cjs` (cobertura 100% em 12 idiomas) passa e agora cobre também as 12 chaves novas; o `i18n-v107` também passa.
- Smoke test do servidor (porta 8787), na cópia de trabalho: health `{"ok":true,"version":"v118","rooms":0}`, `/` 200 com "Web v118" e `id="loading"`, `/js/exp-i18n.js` 200.
- ZIP verificado após extração em `/tmp`: cópia extraída idêntica à de trabalho (`diff -r` sem diferenças) e suíte completa refeita nela (20/20). A v117 foi confirmada intacta.

## Não testado

- Jogar de verdade no navegador (PC/celular): as traduções novas (summary "Controles", botões do menu, "Carregando…", COMPRAR da loja) só foram validadas por código e testes — ninguém viu ainda como ficam na tela em outro idioma, nem se algum texto traduzido estoura o botão ou o `summary` (ex. alemão "Steuerung (1 Spieler)" é mais longo que o pt-BR).
- Celular real: menu em retrato/paisagem com os controles recolhidos; offline no celular com o cache novo (`cappe-v118.0`).
- Qualidade das traduções por falantes nativos (pendente desde a v107) — as 12 chaves novas foram traduzidas por dicionário, sem revisão nativa.

## O que fica para a v119

1. **Playtest do Victor** (bloqueia o resto): abrir o menu no PC e no celular, trocar o idioma para inglês e outro idioma, abrir os controles, ver o loading e a loja — e dizer se os textos traduzidos cabem nos botões e se o menu agora parece profissional em outro idioma.
2. Traduzir os rótulos da tela Opções (~60 textos sem chave, ex. "Antialiasing (suavização)", "Escala de renderização", "Controles de toque (joystick virtual na tela)") e as descrições do códex da História — o maior resto de pt-BR do jogo.
3. Revisão das traduções por falantes nativos (pendente desde a v107).
4. Co-op online de verdade vs. manter online só como presença; layout de toque; gráfico padrão em celular fraco (Alto vs. Médio).
