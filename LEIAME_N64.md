# Xargon 64 — port do Xargon para Nintendo 64 (libdragon)

Base: [Malvineous/xargon](https://github.com/Malvineous/xargon), o port SDL do código-fonte oficial do Xargon (GPLv3).
A camada SDL foi trocada por uma camada **libdragon**. O fonte original do DOS ([dos-games/vanilla-xargon](https://github.com/dos-games/vanilla-xargon)) serviu de referência.

## Pastas

| Pasta | Conteúdo |
|---|---|
| `src/` | Código do jogo (cópia do port SDL com as mudanças para N64) |
| `n64/n64_port.cpp` | Vídeo, controle, tempo e áudio (mixer da libdragon: música `.wav64` + efeitos VOC) |
| `n64/n64_rspq_fix.c` | Proteção contra o RSP travar durante a mistura de som no console real (a mesma do port do Heretic) |
| `tools/cmf2wav.cpp` | Ferramenta de PC: renderiza as músicas CMF em WAV com o OPL do DOSBox (`src/dbopl.cpp`) |
| `assets/splash/` | Abertura: logo da P.E.M Games (`pem_logo.png`) e a tela pronta (`abertura.bin`, 320x240 RGBA5551). Para mudar o texto, edite e rode `tools/gerar_abertura.ps1` |
| `MANUAL.txt` | Manual do jogador (para distribuir junto com a ROM) |
| `n64/n64_file.cpp` | Arquivos: lê de `rom:/`; gravações ficam na RAM e, com cartão SD, em `sd:/xargon/` |
| `data/ep1..ep3/` | **Coloque aqui os arquivos de dados de cada volume** |
| `upstream/` | (opcional, fora do Git) clone de [Malvineous/xargon](https://github.com/Malvineous/xargon) para comparar |
| `ref-vanilla/` | (opcional, fora do Git) clone de [dos-games/vanilla-xargon](https://github.com/dos-games/vanilla-xargon) |

## Como compilar

1. Copie os arquivos do DOS de cada volume para `data/ep1/`, `data/ep2/` e `data/ep3/` (`GRAPHICS.XR1`, `AUDIO.XR1`, `TILES.XR1`, `BOARD_*.XR1`, `SONG_*.XR1`, `INTRO.XR1`, `DEMO_MAC.XR0`...). A caixa das letras não importa. Os arquivos `.EXE`, `.DOC`, `.TXT` e o `CONFIG.XR?` do DOS ficam de fora da ROM automaticamente. Os três volumes são freeware e podem ser baixados em [classicdosgames.com](http://www.classicdosgames.com/game/Xargon.html).
2. No terminal (Git Bash/MSYS):

```sh
export N64_INST=/c/n64-toolchain
export PATH=/c/n64-toolchain/bin:$PATH
make            # xargon64.z64, com os três volumes
make codigo     # só compila o código (não precisa dos dados)
```

O build também precisa do g++ do MSYS2 (`C:/msys64/mingw64/bin/g++.exe`) para a ferramenta que renderiza as músicas (fica em cache em `build/wav/`). A ROM tem uns 57 MB.

## Os três volumes numa ROM

Ao ligar aparece a abertura (logo da P.E.M Games e o aviso de jogo de fã com os créditos do Allen Pilgrim e da Epic MegaGames; A, B ou Start pulam) e depois a tela **XARGON 64** para escolher o volume (direcional + A ou Start), com a música `song_d`. A última escolha fica guardada (`volume.n64` no SD).

- Os arquivos de dados não se repetem entre volumes (`.xr1`, `.xr2`, `.xr3`), e os `.xr0` são iguais nos três, então tudo vai para a mesma pasta da ROM. Saves e recordes também são separados por volume (`save_N.xr1`, `config.xr2`...).
- O código que muda por volume fica em `src/x_vol1.cpp`, `x_vol2.cpp` e `x_vol3.cpp` (sem alterações). O Makefile compila cada um com os nomes trocados (`xshafile` → `xshafile_v1` etc.), e `src/x_volsel.cpp` copia os do volume escolhido para os nomes que o resto do jogo usa.
- Para trocar de volume, é preciso desligar/resetar o console.

## Controles

| N64 | Ação |
|---|---|
| D-pad / analógico | Andar, subir/descer, navegar nos menus |
| A | Pular · confirmar nos menus |
| B | Atirar · confirmar nos menus |
| Z | Inventário (Enter) |
| Start | Menu (Esc) |
| L | Ajuda (F1) |
| R | Pausa |
| C▲ | "Sim" (Y) |
| C▼ | Loja (B) |
| C◀ / C▶ | Salvar / Carregar |

O mapa está em `keymap[]`, em `n64/n64_port.cpp`.

**Nomes (saves e recordes):** abre um teclado na tela. Direcional escolhe a letra, **A** digita, **B** apaga, **Start** (ou o botão OK) confirma. Nome vazio vira "N64". Fica em `winput_n64`, em `src/windows.cpp`.

## O que mudou no código do jogo

- **Endianness** (o N64 é big-endian e os dados são do DOS, little-endian): `src/xr_endian.h` e trocas de bytes em `loadboard`/`saveboard` (`_xargon.cpp`), `init_info` (`x_info.cpp`), `shm_do`/`xlate_table` (`shapeman.cpp`) e `snd_init` (`music.cpp`). As fases salvas continuam no formato do DOS.
- `port.h`: sem SDL; `open/read/write/lseek/close/remove` viram as funções de `n64_file.cpp`.
- `gamectrl.cpp`: eventos do SDL → fila de teclas gerada pelo controle.
- `graphics.cpp`: paleta e fades via `n64_set_palette_rgb`/`n64_present`.
- `_xargon.cpp`: `main` → `xargon_main`; erros fatais mostram uma tela de erro.
- `windows.cpp`: teclado na tela para digitar nomes.

## Música

As músicas do Xargon são CMF (MIDI para o chip OPL2). Emular o OPL no N64 custava uns 60% da CPU, então elas são **renderizadas no PC durante o build**:

1. `tools/cmf2wav.cpp` (compilado com o g++ do MSYS2, `C:/msys64/mingw64`) toca cada `SONG_*.XR?` no emulador de OPL2 do DOSBox e grava uma passada completa em WAV de 22050 Hz, mono, com volume normalizado. O player de CMF fica em `tools/cmf_player.inc` (modo melódico com 9 vozes e modo rítmico com a bateria do OPL).
2. O `audioconv64` converte para `rom:/music/song_N.xr?.wav64` com VADPCM (`MUSIC_COMPRESS=1`).
3. No N64, o mixer da libdragon toca a música em loop no canal 0 e os efeitos VOC no canal 1.

Para usar outro g++: `make HOSTCXX=/caminho/g++.exe`. Para músicas sem compressão (ROM maior): `make MUSIC_COMPRESS=0`.

## Saves

Com cartão SD (flashcart ou emulador com SD), saves e recordes vão para `sd:/xargon/`. Sem SD, ficam só na RAM até desligar. A fase temporária (`board_t`), usada ao voltar ao mapa, fica sempre na RAM.

## Testes no ares (v148)

Testado no ares com o episódio 1: título, menus, mapa, inventário, menu de opções, recordes e o Demo-Preview (fases rolando, inimigos, itens e pontuação). O episódio 2 chegou até o menu principal. Na ROM única: menu de volumes, abertura do volume 3, salvar com o teclado na tela e o nome aparecendo na lista de saves.

No ares desta máquina, o teclado está mapeado assim: Enter = Start, `e` = A, `f` = B, espaço = Z, `w`/`a`/`s`/`d` = direcional.

## Problemas conhecidos / próximos passos

1. Música conferida de ouvido no ares (toca certo). O volume da música e dos efeitos se ajusta em `MUSIC_VOL` e `SFX_VOL` (`n64_port.cpp`).
2. Salvar no cartão SD foi confirmado no console (flashcart com SD). Rumble Pak, tela cheia e jogar sem Expansion Pak ainda não foram testados no console.
3. `uncrunch` só desenhava a tela de "detectando hardware" do DOS (`CFG_WIN`) e `scroll()` só é usado num modo que o jogo não usa aqui; as duas continuam vazias. Ajuda, história, créditos e as outras telas de texto funcionam (testado no ares).
4. O jogo usa 320x200. Na tela inicial, **R** escolhe entre NORMAL (centralizada em 320x240, com faixas pretas) e CHEIA (esticada para 240 linhas, repetindo uma a cada 5). Fica em `n64_present`.
5. Correções para big-endian já feitas além da leitura de arquivos: `extern int gamecount` em `gamectrl.cpp` (a variável é `int16_t`) e `seekplayer`, que recebia ponteiros desalinhados para campos da struct `packed` e travava a demo.
6. **Rolagem com uma página só** (`refresh` em `x_objman.cpp`): o DOS desenhava alternando duas páginas de vídeo, então cada página estava dois quadros atrasada e a rolagem compensava com `scrollxd+oldscrollxd`. No N64 há um buffer só, e isso rolava a tela demais, deixando rastros de árvores no mapa. Agora rola só o quadro atual. O `pageflip` continua alternando as páginas *lógicas* (sem trocar de buffer), porque as marcas de redesenho `mod_page0/1` dependem disso para apagar a posição antiga do herói (sem isso ficava um rastro do herói no mapa).
7. **SD:** monta a partição 0 e grava com FatFs direto (`f_open`/`f_write`/`f_sync` em `0:/xargon/`), como o port do Heretic, que salva no ED64 Plus. Grava num `.tmp`, confere o tamanho e só então renomeia. Ao ligar, faz um teste de gravação. O ares não emula cartão SD, então lá os saves ficam só na RAM.
8. **Rumble Pak** (controle 1): `n64_rumble(ms)` em `n64_port.cpp`. Vibra 200 ms quando o herói leva dano, 700 ms quando morre (`p_ouch`, em `x_objman.cpp`) e 80 ms em cada explosão (`explode2`, em `x_obj.cpp`). **L** na tela inicial liga/desliga.
9. **Vazamento de memória corrigido** em `shapeman.cpp`: o port SDL tinha comentado os `free()` das tabelas de gráficos (`//PORT`), provavelmente porque a marca `LOST` ("tabela não existe") não pode ser liberada. Cada fase nova recarregava os gráficos sem soltar os antigos (até ~700 KB por vez). Agora libera tudo, menos o `LOST`. Pico medido no ares: ~2 MB de heap.

## Licenças

- Código: GPLv3 (`COPYING`), herdada do port de Adam Nielsen.
- Dados do jogo: freeware, conforme `Kiloblaster_and_Xargon_Freeware_License.txt`.
