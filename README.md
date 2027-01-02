<h1 align="center"><img src="docs/img/marca/replay.png" alt="REPLAY" width="380"></h1>

<p align="center"><b>Todos os seus jogos numa tela só.</b></p>

<p align="center">Tela inicial para Xbox 360 desbloqueado (RGH ou JTAG). Organiza os jogos por console, mostra capa, vídeo e descrição, abre cada jogo no emulador certo e tem uma loja própria. Tudo pelo controle.</p>

<p align="center"><img src="docs/img/telas/sistemas-megadrive.jpg" alt="Tela de sistemas do REPLAY" width="100%"></p>

<!-- versao -->
**Versão atual: 0.3.79** (build 101) · 37 emuladores · 02/01/2027
<!-- /versao -->

Português · [English](README.en.md) · Site: **[replay.jcgweb.com.br](https://replay.jcgweb.com.br)**

<p align="center"><a href="https://chat.whatsapp.com/IZCbadrccLsJng9hiUmrIn"><img src="docs/img/icones/whatsapp.svg" width="20" height="20" alt="" align="top"> <b>Grupo no WhatsApp</b></a> &nbsp;·&nbsp; <a href="https://t.me/+LmuCqUzmQmdkNzQx"><img src="docs/img/icones/telegram.svg" width="20" height="20" alt="" align="top"> <b>Grupo no Telegram</b></a></p>

Este é o repositório oficial do REPLAY, mantido pelo autor, [jeffersoncgo](https://github.com/jeffersoncgo). Aqui ficam os programas prontos para o console, enviados pelo REPLAY Studio a cada versão pública. O código-fonte não está neste repositório.

## Índice

- [O que é](#o-que-é)
- [Telas](#telas)
- [Jogos rodando](#jogos-rodando)
- [O que ele faz](#o-que-ele-faz)
- [Emuladores](#emuladores)
- [Medido no console](#medido-no-console)
- [Instalar](#instalar)
- [Perguntas](#perguntas)
- [O que há neste repositório](#o-que-há-neste-repositório)
- [Autoria e créditos](#autoria-e-créditos)
- [Licenças](#licenças)

## O que é

O REPLAY é uma tela inicial (launcher) para o Xbox 360 com RGH ou JTAG. Você liga o console e encontra os seus jogos separados por console, cada um com capa, logotipo, vídeo e descrição. Ao escolher um jogo, ele abre no emulador certo, na proporção original da época.

Os emuladores são programas do próprio REPLAY: cada um junta um núcleo de emulação ao player do REPLAY, que cuida de vídeo, som, controle, saves, estados salvos e do menu dentro do jogo. Os de PlayStation, Nintendo 64, Saturn e PSP desenham pelo chip gráfico do Xbox 360.

O REPLAY é gratuito e sem fins comerciais. Nenhum jogo e nenhuma BIOS de console vêm com ele.

## Telas

Todas as imagens foram capturadas num Xbox 360 de verdade.

<table>
<tr>
<td width="50%"><img src="docs/img/telas/lista-jogos-super-nintendo.jpg" alt="Lista de jogos"><br><b>Lista de jogos.</b> Ao parar num jogo, a capa aparece e o vídeo dele começa a tocar na TV do console. Embaixo ficam descrição, lançamento, gênero e desenvolvedora.</td>
<td width="50%"><img src="docs/img/telas/lista-jogos-psp.jpg" alt="Lista de jogos de PSP"><br><b>Um console, uma cara.</b> Cada sistema tem a própria moldura: o jogo de PSP toca na tela do PSP, o de Mega Drive numa TV de tubo.</td>
</tr>
<tr>
<td><img src="docs/img/telas/jogo-mega-drive.jpg" alt="Jogo de Mega Drive rodando"><br><b>Jogando.</b> O jogo abre direto no emulador certo, na proporção original da época.</td>
<td><img src="docs/img/telas/jogo-psp.jpg" alt="Jogo de PSP rodando"><br><b>PSP no Xbox 360.</b> O emulador de PSP é adaptação própria do REPLAY e traduz o código do jogo para o processador do Xbox. Aqui, God of War: Chains of Olympus.</td>
</tr>
<tr>
<td><img src="docs/img/telas/menu-do-jogo.jpg" alt="Menu dentro do jogo"><br><b>Menu dentro do jogo.</b> BACK + START pausa e abre o menu: salvar e carregar estado, reiniciar, proporção da tela, filtro de imagem, botões e as opções do emulador.</td>
<td><img src="docs/img/telas/sobre-do-emulador.jpg" alt="Sobre do emulador"><br><b>Sobre.</b> Cada emulador mostra quem o fez e em que trabalho ele se baseia.</td>
</tr>
<tr>
<td><img src="docs/img/telas/menu-principal.jpg" alt="Menu principal"><br><b>Menu.</b> START abre tudo num lugar só: ajustes, busca de capas e vídeos, Downloads, conta, gerenciador de arquivos e reinício.</td>
<td><img src="docs/img/telas/downloads-emuladores.jpg" alt="Downloads: emuladores"><br><b>Downloads: emuladores.</b> Cada emulador é um item. Você instala só os que vai usar, e o REPLAY fica leve.</td>
</tr>
<tr>
<td><img src="docs/img/telas/downloads-emulador-pagina.jpg" alt="Página de um item"><br><b>Página de um item.</b> Versão, tamanho, licença, em que projeto ele se baseia e o que mudou na última versão. Instalar, atualizar e remover ficam aqui.</td>
<td><img src="docs/img/telas/downloads-descansos-de-tela.jpg" alt="Descansos de tela"><br><b>Descansos de tela.</b> Ficam em Downloads, e a lista cresce com o tempo. Dá para ver a prévia antes de instalar.</td>
</tr>
<tr>
<td><img src="docs/img/telas/descanso-corrida-noturna.jpg" alt="Descanso de tela rodando"><br><b>Descanso de tela rodando.</b> A Corrida Noturna, com hora e data. Entra sozinho depois de um tempo sem mexer no controle.</td>
<td><img src="docs/img/telas/gerenciador-de-arquivos.jpg" alt="Gerenciador de arquivos"><br><b>Gerenciador de arquivos.</b> Mostra os discos com o espaço livre e deixa abrir, mover e apagar arquivos sem sair do REPLAY.</td>
</tr>
</table>

## Jogos rodando

Capturas feitas no console, com os emuladores do REPLAY. Os jogos não acompanham o REPLAY: cada pessoa usa os seus.

<table>
<tr>
<td width="33%"><img src="docs/img/jogos/psp-god-of-war-chains-of-olympus.jpg" alt="God of War: Chains of Olympus"><br><b>God of War: Chains of Olympus</b><br>PSP · PPSSPP</td>
<td width="33%"><img src="docs/img/jogos/n64-super-mario-64.jpg" alt="Super Mario 64"><br><b>Super Mario 64</b><br>Nintendo 64 · xbox64</td>
<td width="33%"><img src="docs/img/jogos/psx-crash-bandicoot-warped.jpg" alt="Crash Bandicoot: Warped"><br><b>Crash Bandicoot: Warped</b><br>PlayStation · PCSXR-360</td>
</tr>
<tr>
<td><img src="docs/img/jogos/snes-super-mario-world.jpg" alt="Super Mario World"><br><b>Super Mario World</b><br>Super Nintendo · Snes9x 2010</td>
<td><img src="docs/img/jogos/megadrive-sonic-the-hedgehog-2.jpg" alt="Sonic the Hedgehog 2"><br><b>Sonic the Hedgehog 2</b><br>Mega Drive · Genesis Plus GX</td>
<td><img src="docs/img/jogos/saturn-mega-man-x4.jpg" alt="Mega Man X4"><br><b>Mega Man X4</b><br>Saturn · YabaSanshiro</td>
</tr>
<tr>
<td><img src="docs/img/jogos/n64-mario-kart-64.jpg" alt="Mario Kart 64"><br><b>Mario Kart 64</b><br>Nintendo 64 · xbox64</td>
<td><img src="docs/img/jogos/psp-burnout-legends.jpg" alt="Burnout Legends"><br><b>Burnout Legends</b><br>PSP · PPSSPP</td>
<td><img src="docs/img/jogos/psx-street-fighter-alpha-3.jpg" alt="Street Fighter Alpha 3"><br><b>Street Fighter Alpha 3</b><br>PlayStation · PCSXR-360</td>
</tr>
<tr>
<td><img src="docs/img/jogos/n64-zelda-ocarina-of-time.jpg" alt="The Legend of Zelda: Ocarina of Time"><br><b>The Legend of Zelda: Ocarina of Time</b><br>Nintendo 64 · xbox64</td>
<td><img src="docs/img/jogos/snes-donkey-kong-country.jpg" alt="Donkey Kong Country"><br><b>Donkey Kong Country</b><br>Super Nintendo · Snes9x 2010</td>
<td><img src="docs/img/jogos/megadrive-streets-of-rage-2.jpg" alt="Streets of Rage 2"><br><b>Streets of Rage 2</b><br>Mega Drive · Genesis Plus GX</td>
</tr>
<tr>
<td><img src="docs/img/jogos/psp-tekken-6.jpg" alt="Tekken 6"><br><b>Tekken 6</b><br>PSP · PPSSPP</td>
<td><img src="docs/img/jogos/snes-zelda-a-link-to-the-past.jpg" alt="The Legend of Zelda: A Link to the Past"><br><b>The Legend of Zelda: A Link to the Past</b><br>Super Nintendo · Snes9x 2010</td>
<td><img src="docs/img/jogos/nes-super-mario-bros-3.jpg" alt="Super Mario Bros. 3"><br><b>Super Mario Bros. 3</b><br>Nintendo (NES) · Nestopia</td>
</tr>
<tr>
<td><img src="docs/img/jogos/fbneo-contra.jpg" alt="Contra"><br><b>Contra</b><br>Arcade · FinalBurn Neo</td>
<td><img src="docs/img/jogos/gbc-zelda-links-awakening-dx.jpg" alt="The Legend of Zelda: Link's Awakening DX"><br><b>The Legend of Zelda: Link's Awakening DX</b><br>Game Boy Color · Gambatte</td>
<td><img src="docs/img/jogos/mame-ms-pac-man.jpg" alt="Ms. Pac-Man"><br><b>Ms. Pac-Man</b><br>Arcade · MAME 2003-Plus</td>
</tr>
</table>

## O que ele faz

- **Lê as suas pastas de jogos.** Coloque os jogos em `Roms\megadrive`, `Roms\snes` e assim por diante, num HD ou pendrive. O REPLAY acha as pastas, entende subpastas e avisa quando entram jogos novos. Os jogos estão em outro lugar? Aponte cada console para a pasta que quiser.
- **Busca capa, logo, vídeo e descrição.** Procura sozinho em várias fontes e confere cada imagem antes de usar. Se a escolha não agradar, a busca manual mostra as opções de todas as fontes.
- **Abre cada jogo no emulador certo.** Emuladores feitos para o REPLAY, de Atari 2600 a PSP. Um console pode ter mais de um, um mais leve e outro mais fiel, e você escolhe qual usar.
- **Menu dentro do jogo.** Estados salvos com confirmação antes de sobrescrever, proporção da tela, filtro de imagem, botões, opções do emulador por jogo ou para todos, e um painel de estatísticas com fps e tempo de cada quadro.
- **Downloads, pelo controle.** Emuladores, aplicativos, mods e descansos de tela, numa fila com o progresso de cada item.
- **Busca e coleções.** Y procura em todos os consoles de uma vez, sem ligar para acento ou maiúscula. Favoritos, jogados recentemente, nunca jogados e gêneros viram coleções sozinhos.
- **Jogos de Xbox 360 na mesma estante.** Os jogos do próprio Xbox 360 aparecem junto dos outros, com capa e tempo jogado.
- **Atualiza sem dor de cabeça.** O REPLAY procura versões novas sozinho. Se uma atualização não abrir três vezes seguidas, ele volta para a versão anterior.
- **Pode ser a tela inicial do console.** O ajuste "Abrir o REPLAY ao ligar o Xbox" faz isso, e ele convive com a Aurora.

## Emuladores

A lista completa, com arquivo, tamanho e licença de cada um, está em [`emuladores/`](emuladores/README.md).

| Console | Emulador do REPLAY baseado em |
|---|---|
| PSP | PPSSPP, levado ao Xbox 360 pelo REPLAY |
| PlayStation | PCSXR-360 |
| Nintendo 64 | xbox64 (Wii64, com melhorias do GLideN64) |
| Saturn | YabaSanshiro |
| Super Nintendo | Snes9x e Snes9x 2010 |
| Mega Drive, Master System, Game Gear, Sega CD | Genesis Plus GX |
| Sega 32X | PicoDrive |
| Nintendo (NES) | Nestopia |
| Game Boy e Game Boy Color | Gambatte |
| Game Boy Advance | mGBA e VBA Next |
| Arcade | FinalBurn Neo, FBANext e MAME 2003-Plus |
| PC Engine, PC-FX, Atari Lynx, Neo Geo Pocket, Virtual Boy, WonderSwan | Beetle (Mednafen) |
| Amiga | PUAE |
| Atari 2600, Atari 800 e 5200 | Stella 2014 e Atari800 |
| Commodore 64, MSX, ZX Spectrum, Sharp X68000 | Frodo, blueMSX, Fuse e PX68k |
| 3DO | 3dox (Opera) |
| DOS, ScummVM, Doom, Quake, OutRun | DOSBox Pure, ScummVM, PrBoom, TyrQuake e Cannonball |

## Medido no console

Números medidos num Xbox 360 de verdade, não num PC. Um jogo de 60 fps tem 16,7 ms para produzir cada quadro; 6 ms quer dizer que o console usa cerca de um terço do tempo e tem folga.

| Console | Jogo | Velocidade | Tempo por quadro |
|---|---|---|---|
| PSP | God of War: Chains of Olympus | 60 fps | 10,4 ms |
| PlayStation | Crash Bandicoot: Warped | 60 fps | 11 ms |
| PlayStation | Alundra | 60 fps | 6,7 ms |
| Nintendo 64 | Super Mario 64 | 60 fps | 6,3 ms |
| Nintendo 64 | Mario Kart 64 | 60 fps | 7,5 ms |
| Nintendo 64 | Star Fox 64 | 60 fps | 10,4 ms |
| Saturn | Mega Man X4 | 60 fps | 6,8 ms |
| Saturn | Burning Rangers | 60 fps | 7,4 ms |
| Saturn | Radiant Silvergun | 60 fps | 7,9 ms |
| Saturn | Panzer Dragoon II Zwei | 60 fps | 9,5 ms |
| Arcade | OutRun | 60 fps | 12 ms |
| Amiga | Lotus Turbo Challenge 2 | 50 fps | 6,2 ms |
| Amiga | Speedball 2 | 50 fps | 5,4 ms |
| Amiga | Turrican | 50 fps | 6,5 ms |
| Amiga | Empire Soccer (Amiga 500) | 50 fps | 9,9 ms |

Os jogos de Amiga da tabela são europeus (PAL), que no Amiga rodam a 50 quadros por segundo: 50 fps é a velocidade cheia deles, e cada quadro tem 20 ms.

Média por console, todos a 60 fps: Game Gear 1,2 ms · Game Boy 1,3 · Master System 1,5 · Game Boy Color 1,6 · Atari 2600 1,9 · PC Engine 3,5 · Nintendo (NES) 5,5 · Mega Drive 5,5 · Super Nintendo 5,7 · Sega 32X 6,6 · Game Boy Advance 10,0.

Nem tudo roda em velocidade cheia. Placas de arcade 3D pesadas e jogos de Amiga 1200 ainda ficam abaixo, e alguns jogos de PSP têm pequenas falhas de imagem ou de carregamento. As medidas são de dezembro de 2026, em versões anteriores à atual.

## Instalar

Você precisa de um Xbox 360 com RGH ou JTAG e de um HD interno ou USB com espaço para os jogos.

1. **Baixe.** Use `Code > Download ZIP` nesta página, ou `git clone`. Dentro há uma pasta chamada `Replay`.
2. **Leve a pasta para o console.** Copie a pasta `Replay` para um pendrive ou HD USB e ligue no Xbox 360, ou envie pela rede com um programa de FTP. Qualquer lugar do disco serve.
3. **Abra o REPLAY.** No console, abra o arquivo `default.xex` que está dentro da pasta, pela Aurora ou pelo gerenciador de arquivos que você já usa.
4. **Instale os emuladores.** Em `START > Downloads > Emuladores`, instale os dos consoles que você quer jogar. Sem internet no console, copie os arquivos de [`emuladores/`](emuladores/) para `Replay\player\`.
5. **Traga os jogos.** Use os seus, numa pasta `Roms` com uma subpasta por console.

Para conferir o que baixou, [`SHA256SUMS.txt`](SHA256SUMS.txt) traz o SHA-256 de cada arquivo.

### Capa para a Aurora

Se você abre o REPLAY pela Aurora, esta capa deixa ele com cara de jogo na sua lista. Baixe a imagem e escolha ela como capa do REPLAY na Aurora.

<a href="docs/img/aurora/replay-capa-aurora.jpg"><img src="docs/img/aurora/replay-capa-aurora.jpg" width="360" alt="Capa do REPLAY para a Aurora"></a>

## Perguntas

**É de graça?** Sim. O REPLAY é gratuito e sem fins comerciais.

**Funciona em qualquer Xbox 360?** Só em console desbloqueado com RGH ou JTAG, que roda programas fora da loja oficial. Em console travado ele não abre.

**Precisa de internet?** Para jogar, não. A internet é usada para a tela Downloads, para buscar capas e vídeos e para atualizar o REPLAY.

**Vem com jogos?** Não. Nem jogos, nem BIOS de console.

**Onde tiro dúvidas?** Nos grupos do REPLAY: [WhatsApp](https://chat.whatsapp.com/IZCbadrccLsJng9hiUmrIn) e [Telegram](https://t.me/+LmuCqUzmQmdkNzQx).

**Ele substitui a Aurora?** Não precisa. O REPLAY abre como qualquer programa e pode conviver com a Aurora. Se quiser, o ajuste "Abrir o REPLAY ao ligar o Xbox" faz dele a tela inicial.

**O que acontece com os saves ao atualizar um emulador?** Nada. Jogos, saves e ajustes ficam como estão quando um emulador é atualizado ou removido.

## O que há neste repositório

| Pasta ou arquivo | O que é |
|---|---|
| [`Replay/`](Replay/) | O REPLAY pronto para copiar para o console |
| [`emuladores/`](emuladores/) | Cada emulador do REPLAY, um arquivo `.xex` por emulador |
| [`versao.json`](versao.json) | A versão publicada e a lista dos emuladores, com tamanho e SHA-256 |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | O SHA-256 de cada arquivo das duas pastas |
| `docs/` | As imagens desta página |

As duas pastas, `versao.json` e `SHA256SUMS.txt` são escritos pelo REPLAY Studio a cada versão pública. O histórico de commits e as tags (`v0.3.70-b82` e as seguintes) guardam a data de cada versão.

## Autoria e créditos

**REPLAY, feito por [jeffersoncgo](https://github.com/jeffersoncgo).** Site: [replay.jcgweb.com.br](https://replay.jcgweb.com.br) · Contato: jefferson@jcgweb.com.br · Grupos: [WhatsApp](https://chat.whatsapp.com/IZCbadrccLsJng9hiUmrIn) e [Telegram](https://t.me/+LmuCqUzmQmdkNzQx)

Do mesmo autor: os Downloads (a loja do REPLAY), o REPLAY Studio, o X360 Framework, o player dos emuladores, o plugin do botão Guide e os descansos de tela Aquário, Neve e Relógio.

Este repositório é a origem do REPLAY. Se você o encontrou em outro lugar com outro nome ou outro autor, compare os arquivos com o `SHA256SUMS.txt` e as datas com o histórico daqui.

O REPLAY existe graças ao trabalho de muita gente:

- Os núcleos de emulação são do projeto [Libretro](https://www.libretro.com) e dos projetos de cada emulador, listados em [`emuladores/`](emuladores/README.md).
- Menos os de PSP e ZX Spectrum, os núcleos vêm das fontes do [Salvia](https://github.com/danibiker/Salvia), de danibiker, que os adaptou ao Xbox 360, com mudanças do REPLAY.
- O emulador de PSP se baseia no [PPSSPP](https://www.ppsspp.org), de Henrik Rydgård e equipe.
- O visual padrão se baseia no tema [ARTFLIX](https://github.com/fagnerpc/Alekfull-ARTFLIX), de Alekfull, criado para o RetroBat.
- Os programas são feitos com o xsdk, de Mena, com partes do libxenon e do Xenia.
- Capas, vídeos e textos dos jogos vêm de ScreenScraper, TheGamesDB, IGDB e Libretro Thumbnails.

Os créditos completos estão em [`Replay/assets/credits.txt`](Replay/assets/credits.txt) e aparecem no próprio REPLAY.

## Licenças

O REPLAY é gratuito e sem fins comerciais. Vários dos trabalhos em que os emuladores se baseiam proíbem uso comercial, então nem o REPLAY nem os emuladores podem ser vendidos.

Cada emulador mantém a licença do trabalho em que se baseia: GPL, AGPL, LGPL, MPL ou uso não comercial, conforme a tabela em [`emuladores/`](emuladores/README.md). Os textos das licenças estão em [`Replay/assets/licenses`](Replay/assets/licenses).

O código-fonte das partes cobertas por GPL, AGPL e LGPL, com as mudanças do REPLAY, é entregue a quem pedir pelo contato acima.

## Aviso

REPLAY é um projeto independente, gratuito e sem fins comerciais. Não tem ligação com a Microsoft nem com as fabricantes dos consoles citados. Xbox 360 e os nomes e logotipos dos consoles e jogos pertencem aos seus donos. As imagens de jogos desta página servem só para mostrar os emuladores funcionando.
