# Novidades do port

O Otavix Launcher mostra este arquivo na página "Novidades" do jogo. Cada atualização tem um título
"## <data> · <versão>" e o texto em português (### pt), inglês (### en) e espanhol (### es). As mais novas ficam em cima.

## 25/12/2026 · 0.1.14
### pt
- **Imagem:** as telas de carregamento, de título e de créditos não aparecem mais embaralhadas, com blocos trocados.
- **Save state:** os estados salvos nas versões anteriores não carregam nesta: crie um novo depois de atualizar. O salvamento do próprio jogo continua valendo.
### en
- **Graphics:** the loading, title and credits screens no longer appear scrambled, with misplaced blocks.
- **Save states:** states saved in earlier versions do not load in this one: create a new one after updating. The game's own saves still work.
### es
- **Imagen:** las pantallas de carga, de título y de créditos ya no aparecen desordenadas, con bloques fuera de lugar.
- **Estados guardados:** los estados guardados en versiones anteriores no cargan en esta: crea uno nuevo después de actualizar. Las partidas guardadas del propio juego siguen sirviendo.

## 24/12/2026 · 0.1.13
### pt
- **Gerador:** quando falta o Visual Studio Build Tools ou o Windows SDK, a mensagem do gerador agora aparece em português, inglês e espanhol.
### en
- **Generator:** when Visual Studio Build Tools or the Windows SDK is missing, the generator message now appears in Portuguese, English and Spanish.
### es
- **Generador:** cuando falta Visual Studio Build Tools o el Windows SDK, el mensaje del generador ahora aparece en portugués, inglés y español.

## 22/12/2026 · 0.1.12
### pt
- **Gerador:** nas compilações longas, o aviso "ainda compilando" passa a mostrar o uso de processador e de memória do compilador e a memória livre do PC (no Windows).
- **Gerador:** ao escolher uma ISO que não tem o jogo, a mensagem agora explica o que houve e qual disco usar.
- **Gerador:** se o executável do jogo sumir da pasta do disco extraído, o gerador percebe e extrai o disco de novo.
- **Linux:** as ferramentas de compilação que não estiverem mais na pasta pessoal são refeitas na mesma tentativa.
### en
- **Generator:** during long compilations, the "still compiling" notice now shows the compiler's processor and memory use and the PC's free memory (on Windows).
- **Generator:** when the chosen ISO does not contain the game, the message now explains what happened and which disc to use.
- **Generator:** if the game's executable goes missing from the extracted disc folder, the generator notices and extracts the disc again.
- **Linux:** build tools no longer present in the home folder are set up again in the same attempt.
### es
- **Generador:** en las compilaciones largas, el aviso "todavía compilando" ahora muestra el uso de procesador y de memoria del compilador y la memoria libre del PC (en Windows).
- **Generador:** al elegir una ISO que no contiene el juego, el mensaje ahora explica qué pasó y qué disco usar.
- **Generador:** si el ejecutable del juego desaparece de la carpeta del disco extraído, el generador lo detecta y extrae el disco de nuevo.
- **Linux:** las herramientas de compilación que ya no estén en la carpeta personal se vuelven a preparar en el mismo intento.

## 13/12/2026 · 0.1.11
### pt
- **Motor PS2 0.1.46:** o relógio dos temporizadores do console deixa de perder tiques quando o PC compensa um atraso, e o gerador de números aleatórios do processador vetorial (VU0) passa a ser um só para o jogo todo, como no console (antes cada thread tinha o seu). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.46:** the console timers no longer drop ticks when the PC catches up after a delay, and the vector unit (VU0) random number generator is now a single one for the whole game, as on the console (each thread used to have its own). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.46:** los temporizadores de la consola ya no pierden tics cuando el PC recupera un retraso, y el generador de números aleatorios del procesador vectorial (VU0) pasa a ser uno solo para todo el juego, como en la consola (antes cada hilo tenía el suyo). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 13/12/2026 · 0.1.10
### pt
- **Motor PS2 0.1.45:** o motor passa a ler o processador de geometria (VU1) também de arquivos do disco, lê imagens da parte gráfica pelo canal de vídeo sem travar e corrige a leitura de arquivos do disco. Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.45:** the engine can now read the geometry processor (VU1) code from the disc's files too, reads images back from the graphics chip through the video channel without stalling, and fixes reading files from the disc. In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.45:** el motor ahora también lee el código del procesador de geometría (VU1) de los archivos del disco, lee imágenes de la parte gráfica por el canal de vídeo sin trabarse y corrige la lectura de archivos del disco. En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 08/12/2026 · 0.1.9
### pt
- **Motor PS2 0.1.43:** o motor ganha o que o Onimusha 3 precisou para rodar: blocos de código que o jogo carrega do disco, correções no processador de entrada e saída (IOP), na comunicação com ele (SIF), nos vídeos (IPU/MPEG) e nas transferências de memória (DMA). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.43:** the engine gains what Onimusha 3 needed to run: code blocks the game loads from the disc, and fixes to the input/output processor (IOP), its communication channel (SIF), video playback (IPU/MPEG) and memory transfers (DMA). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.43:** el motor gana lo que Onimusha 3 necesitó para funcionar: bloques de código que el juego carga del disco, y correcciones en el procesador de entrada y salida (IOP), en su comunicación (SIF), en los videos (IPU/MPEG) y en las transferencias de memoria (DMA). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 07/12/2026 · 0.1.8
### pt
- **Linux / SteamOS (beta):** com o motor PS2 0.1.42, o jogo não para mais no primeiro vídeo no Linux. Ele já pode ser gerado com `scripts/linux/gerar.sh --iso <a sua ISO>` e jogado pelo Proton com `jogar.sh`, ou pelo launcher (versão Linux). Testamos num portátil com Linux (Legion Go S): gera do zero, passa pelos vídeos e pelo menu, joga, e o save state salva e carrega. Use o GE-Proton (testado: GE-Proton 11). No Windows nada muda.
### en
- **Linux / SteamOS (beta):** with PS2 engine 0.1.42, the game no longer stops on the first video on Linux. It can now be generated with `scripts/linux/gerar.sh --iso <your ISO>` and played through Proton with `jogar.sh`, or through the launcher (Linux version). We tested on a Linux handheld (Legion Go S): it generates from scratch, gets through the videos and the menu, plays, and save states save and load. Use GE-Proton (tested: GE-Proton 11). Nothing changes on Windows.
### es
- **Linux / SteamOS (beta):** con el motor PS2 0.1.42, el juego ya no se detiene en el primer video en Linux. Ahora se puede generar con `scripts/linux/gerar.sh --iso <tu ISO>` y jugar por Proton con `jogar.sh`, o por el launcher (versión Linux). Lo probamos en una portátil con Linux (Legion Go S): se genera desde cero, pasa los videos y el menú, se juega, y el save state guarda y carga. Usa GE-Proton (probado: GE-Proton 11). En Windows no cambia nada.

## 07/12/2026 · 0.1.7
### pt
- **Não para mais na tela de carregamento (Windows):** em PCs mais fracos o jogo podia ficar parado na caveira em chamas. O motor PS2 0.1.42 garante ao jogo uma parte mínima de cada quadro quando o PC não dá conta; nesses PCs ele fica um pouco mais lento no carregamento, em vez de travar. No nosso PC principal o carregamento inicial também ficou mais rápido. No Linux, onde o jogo parava no primeiro vídeo, a correção ainda está em teste.
- **Gerador:** recompila o jogo quando o código traduzido é mais novo que o executável; no Linux, as mensagens de Proton citam o GE-Proton.
### en
- **No longer stops on the loading screen (Windows):** on slower PCs the game could stay stuck on the flaming skull. PS2 engine 0.1.42 guarantees the game a minimum share of each frame when the PC cannot keep up; on those PCs loading is a little slower instead of freezing. On our main PC the first load also got faster. On Linux, where the game stopped on the first video, the fix is still being tested.
- **Generator:** rebuilds the game when the translated code is newer than the executable; on Linux, the Proton messages point to GE-Proton.
### es
- **Ya no se detiene en la pantalla de carga (Windows):** en PC más modestos el juego podía quedarse detenido en la calavera en llamas. El motor PS2 0.1.42 le garantiza al juego una parte mínima de cada cuadro cuando el PC no da abasto; en esos PC la carga es un poco más lenta en lugar de trabarse. En nuestro PC principal la carga inicial también se volvió más rápida. En Linux, donde el juego se detenía en el primer video, la corrección todavía está en prueba.
- **Generador:** recompila el juego cuando el código traducido es más nuevo que el ejecutable; en Linux, los mensajes de Proton mencionan GE-Proton.

## 06/12/2026
### pt
- **Conhecido:** em PCs mais fracos o jogo pode ficar parado na tela de carregamento (a caveira em chamas) e, no Linux, no primeiro vídeo; ainda investigamos.
### en
- **Known issue:** on slower PCs the game may stay stuck on the loading screen (the flaming skull) and, on Linux, on the first video; we are still investigating.
### es
- **Problema conocido:** en PC más modestos el juego puede quedarse detenido en la pantalla de carga (la calavera en llamas) y, en Linux, en el primer video; todavía lo investigamos.

## 06/12/2026 · 0.1.6
### pt
- **Jogável nos nossos testes:** com o motor PS2 0.1.39, o jogo passa da primeira tela (a caveira em chamas), mostra os vídeos de abertura, o menu e a escolha de dificuldade e entra na primeira fase com imagem e som; o save state salva e carrega.
- **Cartão de memória:** o jogo usa um driver próprio de cartão, que agora o encontra (antes dizia "No memory card inserted").
- **Edição americana:** o port passa a ser da versão americana (SLUS-21306, "Ghost Rider (USA)"); a europeia não serve mais.
- **Gerador atual:** linha de progresso na compilação, ícone da capa e o gerador do Linux (`scripts/linux/gerar.sh`, ainda não testado com este jogo).
### en
- **Playable in our tests:** with PS2 engine 0.1.39, the game gets past the first screen (the flaming skull), shows the intro videos, the menu and the difficulty choice and enters the first level with picture and sound; save states save and load.
- **Memory card:** the game uses its own memory card driver, which now finds the card (it used to say "No memory card inserted").
- **US edition:** the port now uses the US release (SLUS-21306, "Ghost Rider (USA)"); the European one no longer works.
- **Current generator:** build progress line, cover icon and the Linux generator (`scripts/linux/gerar.sh`, not yet tested with this game).
### es
- **Jugable en nuestras pruebas:** con el motor PS2 0.1.39, el juego pasa de la primera pantalla (la calavera en llamas), muestra los vídeos de introducción, el menú y la elección de dificultad y entra en la primera fase con imagen y sonido; el save state guarda y carga.
- **Tarjeta de memoria:** el juego usa su propio controlador de tarjeta, que ahora la encuentra (antes decía "No memory card inserted").
- **Edición estadounidense:** el port pasa a ser de la versión estadounidense (SLUS-21306, "Ghost Rider (USA)"); la europea ya no sirve.
- **Generador actual:** línea de progreso en la compilación, icono de la portada y el generador de Linux (`scripts/linux/gerar.sh`, aún no probado con este juego).

## 02/12/2026 · 0.1.5
### pt
- **Pasta no lugar da ISO:** se você escolher uma pasta, o gerador usa a .iso que estiver nela (até 2 níveis abaixo, como o launcher). Sem nenhuma, ele diz o que achou na pasta (ISO compactada, imagem em outro formato, arquivos extraídos do disco, imagem incompleta ou pasta vazia), em português, inglês e espanhol, em vez de um erro genérico.
### en
- **Folder instead of the ISO:** if you choose a folder, the generator uses the .iso inside it (up to 2 levels down, like the launcher). If there is none, it says what it found in the folder (compressed ISO, image in another format, files extracted from the disc, incomplete image or empty folder), in Portuguese, English and Spanish, instead of a generic error.
### es
- **Carpeta en lugar de la ISO:** si eliges una carpeta, el generador usa la .iso que haya en ella (hasta 2 niveles abajo, como el launcher). Si no hay ninguna, dice lo que encontró en la carpeta (ISO comprimida, imagen en otro formato, archivos extraídos del disco, imagen incompleta o carpeta vacía), en portugués, inglés y español, en lugar de un error genérico.

## 23/11/2026 · 0.1.4
### pt
- **Pasta do port copiada ou movida depois de gerar**: a compilação parava no CMake ("CMakeCache.txt directory ... is different"). Agora o gerador apaga a compilação antiga e compila de novo na pasta nova.
### en
- **Port folder copied or moved after generating**: the build stopped in CMake ("CMakeCache.txt directory ... is different"). The generator now deletes the old build and builds again in the new folder.
### es
- **Carpeta del port copiada o movida después de generar**: la compilación se detenía en CMake ("CMakeCache.txt directory ... is different"). Ahora el generador borra la compilación anterior y compila de nuevo en la carpeta nueva.

## 22/11/2026 · 0.1.3
### pt
- **ISO montada no Windows**: escolhida pela letra do drive (por exemplo, F:\), o gerador agora mostra o caminho do arquivo .iso para escolher no lugar dela.
- **DVD no leitor**: o gerador agora explica que é preciso criar antes a ISO do DVD e escolher esse arquivo.
- **Pasta com a ISO dentro**: com uma só .iso na pasta, o gerador usa essa; com várias, lista os nomes para escolher a certa.
### en
- **ISO mounted in Windows**: when picked by its drive letter (for example, F:\), the generator now shows the path of the .iso file to pick instead.
- **DVD in the drive**: the generator now explains that you first need to make an ISO of the DVD and pick that file.
- **Folder with the ISO inside**: with a single .iso in the folder, the generator uses it; with several, it lists their names so you can pick the right one.
### es
- **ISO montada en Windows**: elegida por la letra de la unidad (por ejemplo, F:\), el generador ahora muestra la ruta del archivo .iso para elegirlo en su lugar.
- **DVD en la unidad**: el generador ahora explica que primero hay que crear la ISO del DVD y elegir ese archivo.
- **Carpeta con la ISO dentro**: con una sola .iso en la carpeta, el generador la usa; con varias, muestra sus nombres para elegir la correcta.

## 06/11/2026 · 0.1.2
### pt
- **Mais fps pelo launcher**: aberto pelo launcher, o jogo deixava de usar a thread própria de desenho e esperava a placa de vídeo a cada quadro. Isso derrubava o fps, principalmente em placas de entrada (RTX 5060, por exemplo). Corrigido.
- Reduções e ampliações de imagem que o jogo faz nos efeitos agora seguem o PS2 ponto a ponto.
- Motor 0.1.2: na próxima geração o gerador refaz da etapa 3 sozinho (o disco extraído continua valendo).
### en
- **More fps from the launcher**: when opened from the launcher, the game stopped using its own drawing thread and waited for the graphics card every frame. That lowered the fps, mostly on entry-level cards (an RTX 5060, for example). Fixed.
- Picture reductions and enlargements the game does in its effects now match the PS2 pixel for pixel.
- Engine 0.1.2: on the next generation the generator redoes it from step 3 on its own (the extracted disc is kept).
### es
- **Más fps desde el launcher**: abierto desde el launcher, el juego dejaba de usar su propio hilo de dibujo y esperaba a la tarjeta gráfica en cada fotograma. Eso bajaba los fps, sobre todo en tarjetas de entrada (una RTX 5060, por ejemplo). Corregido.
- Las reducciones y ampliaciones de imagen que el juego hace en sus efectos ahora siguen a la PS2 píxel a píxel.
- Motor 0.1.2: en la próxima generación el generador rehace desde la etapa 3 solo (el disco extraído se mantiene).


## 06/11/2026 · 0.1.1
### pt
- **Motor próprio**: o gerador não baixa nem compila mais o PS2Recomp. Agora baixa o motor do port pronto (conferido pelo SHA-256) e compila só o código do jogo: mais rápido (de 5 a 30 minutos, conforme o PC), usa menos memória e não precisa de Git.
- **Sem Python**: as ferramentas do gerador agora vêm dentro do motor (um executável só). Basta instalar o Visual Studio Build Tools; Python e Git não são mais necessários.
- Quem já tinha o port gerado: a próxima geração apaga a pasta `ps2recomp\` antiga e refaz da etapa 3 sozinha.
- O gerador ganhou a etapa do VU1 (agora são 7 etapas, como nos outros ports); sem uma receita deste jogo, o VU1 roda no interpretador do motor.
### en
- **Own engine**: the generator no longer downloads or builds PS2Recomp. It now downloads the prebuilt port engine (checked by SHA-256) and builds only the game code: faster (5 to 30 minutes, depending on the PC), less memory, and no Git needed.
- **No Python**: the generator tools now ship inside the engine (a single executable). Only Visual Studio Build Tools is needed; Python and Git are no longer required.
- If you had already generated the port: the next generation deletes the old `ps2recomp\` folder and redoes it from step 3 on its own.
- The generator gained the VU1 step (7 steps now, like the other ports); without a recipe for this game, the VU1 runs on the engine's interpreter.

## 26/10/2026 · 0.1.0
### pt
- **Primeira versão de testes.** O gerador recompila o jogo a partir da sua ISO (versão europeia).
- O jogo inicia, carrega os módulos do console (inclusive os do RenderWare, num IOP emulado) e mostra a primeira tela. **Ainda não dá para jogar.**
### en
- **First test version.** The generator rebuilds the game from your ISO (European release).
- The game boots, loads the console modules (including the RenderWare ones, on an emulated IOP) and shows its first screen. **Not playable yet.**
