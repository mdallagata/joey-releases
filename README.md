# Joey the Passion — port nativo (beta cerrada)

Port no oficial y hecho por fans de **Yu-Gi-Oh! Power of Chaos: Joey the Passion** (PC, 2004) para **Android, Mac y Windows**.
El juego se reescribió en C con SDL3 a partir del estudio del ejecutable original: la beta todavía tiene diferencias de lógica y animaciones respecto al original.

> ⚠️ **Este repo no incluye ningún archivo del juego.** Para jugar necesitás tu propia copia original de Joey the Passion, de donde salen `data.dat` (obligatorio) y `Voice.dat` (voces, opcional).
> Proyecto personal, sin fines de lucro y sin relación con Konami. Yu-Gi-Oh! y Power of Chaos son marcas de sus respectivos dueños.

**Estado:** beta cerrada · Progreso en vivo: https://mdallagata.github.io/joey-landing/

**Actualización del 25 de diciembre** · Android 1.71, Windows 156, Joey.app 114 y paquete Mac 161. En Android usá «Elegir archivos» para importar varios archivos juntos. Hace falta una cuenta de Google; la primera vez, con internet. Después podés jugar la campaña sin conexión. Usá la misma cuenta de tu partida. Para jugar online, ambos deben actualizar a la versión de su plataforma y crear una sala nueva.

En tu perfil podés consultar las temporadas de Ranked y tu mejor rango registrado. Las repeticiones permiten pausar, avanzar un paso, ir al siguiente turno, cambiar la velocidad y compartir el registro sin nombres.

En **Online → Duelos en vivo** podés mirar partidas normales de amigos y partidas Ranked. Vas a ver nombres, rangos y puntos de vida. El juego abierto te avisa cuando un amigo se conecta, busca Ranked o te invita. Al terminar, el marcador entre ambos se calcula con el historial de ese equipo.

Al reportar un error podés revisar la versión, la plataforma y las últimas acciones antes de enviarlas. El resumen automático excluye mensajes, correos y códigos de sala.

[Reportar un error](https://mdallagata.github.io/joey-landing/reportar.html) · Usá Google. El reporte es privado.

## Índice

- [Qué tiene](#qué-tiene)
- [Instalación](#instalación): [Android](#android) · [Windows](#windows) · [Mac](#mac-chip-apple-o-intel-macos-11)
- [Imágenes en alta resolución (opcional)](#imágenes-en-alta-resolución-opcional)
- [Online (en prueba)](#online-en-prueba)
- [Reportar errores](#reportar-errores)
- [Compilar](#compilar)

## Qué tiene

- Campaña completa contra Joey con su IA original, niveles, rachas y premios de cartas.
- Las 350 cartas del set de Joey con sus efectos.
- Duelo vertical y controles táctiles en el celular: diálogos, menús y lista de cartas pensados para el dedo, con letra grande. En PC se juega como el original.
- Gráficos y letras en alta resolución: nítido en Full HD, 2K y 4K, y sin bordes negros en pantallas 16:9.
- ATK/DEF de cada monstruo a la vista en el campo (azul si subió, rojo si bajó).
- Online con dos modos. Normal permite salas por código. Ranked busca un rival, cuenta para el ELO y da una carta del set de Joey al ganar un duelo de al menos tres turnos.
- En el celular: volumen separado, vibración, botón Atrás, toques más fáciles y pantalla encendida durante el duelo.
- Joey comenta el duelo con su voz y sus frases originales: invocaciones, golpes, trampas, pocos LP (en el celular, sin frenar la partida).
- En el celular, si salís de la app en medio de un duelo, al volver seguís donde estabas.
- Guardado en la nube (cuenta de Google): la misma partida en el celular, la Mac y la PC.
- Online entre dos jugadores (en prueba): amigos, invitaciones, rankings con ELO, partida rápida y revancha.
- Se actualiza solo en las tres plataformas (en Android, la mayoría de las actualizaciones se bajan sin reinstalar).

- Modo TORNEO (al mejor de 3 contra Joey), Rango del duelista y Repetición del último duelo.
- Online: chat, zumbido, notas de voz, lista de conectados, duelo por LAN y cambio de nick (en prueba).

## Instalación

### Android
1. Bajá el APK: [joey.apk](https://github.com/mdallagata/joey-releases/raw/main/joey.apk)
2. Abrilo y aceptá instalar apps de origen desconocido si el celular lo pide.
3. Abrí **Joey the Passion**: en el panel tocá **Elegir archivos** y elegí `data.dat` (obligatorio) y, si los tenés, `Voice.dat` y `hd.dat`. Pasalos antes al celular desde tu copia del juego: el panel los busca en Descargas, WhatsApp y Telegram.
4. Iniciá sesión con Google para jugar. Se necesita conexión al entrar.

### Windows

Si ya tenés el juego, cerralo y volvé a abrir `joey.exe` desde su carpeta. A partir de Windows 87, las actualizaciones descargan los componentes que cambiaron y vuelven a abrir el juego. También podés usar **Actualizar y reiniciar** en el launcher.

Para instalar por primera vez, seguí estos pasos.

1. Bajá [joey_windows.zip](https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip) y descomprimilo.
2. Abrí `joey.exe` desde la carpeta descomprimida. Si Windows muestra "Windows protegió su PC", elegí **Más información → Ejecutar de todas formas**.
3. En el launcher, tocá **Elegir archivos** para importar `data.dat` y, si los tenés, `Voice.dat` y `hd.dat`. El launcher indica cuáles encontró y comprueba actualizaciones. La versión del paquete figura en `version.txt`.

### Mac (chip Apple o Intel, macOS 11+)
1. Bajá [Joey.zip](https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip), descomprimilo y arrastrá **Joey.app** a Aplicaciones.
2. La primera vez macOS avisa que no puede verificar al desarrollador: **Configuración del Sistema → Privacidad y seguridad → Abrir igual**.
3. En el launcher, tocá **Elegir archivos** para importar `data.dat` de tu copia del juego. Podés importar `Voice.dat` y `hd.dat` en el mismo paso o agregarlos después.

## Imágenes en alta resolución (opcional)

El juego puede usar las imágenes de la interfaz reescaladas x2 con IA (estilo anime): menús, tablero, efectos, retratos. Van en un archivo aparte, `hd.dat`, que **cada uno genera con su propia copia del juego** (no se distribuye, porque es arte del original). Sin `hd.dat` el juego se ve igual que siempre.

La herramienta que arma `hd.dat` a partir de tu `data.dat` (usa [Real-ESRGAN ncnn](https://github.com/xinntao/Real-ESRGAN), ~144 MB con todas las cartas) viene en el zip de Mac (`herramientas/hd/armar_hd.sh`, necesita ImageMagick). Después se copia junto a `data.dat`.

## Online (en prueba)

En **Jugadores**, tocá **Ver duelo** para mirar partidas normales de amigos o partidas Ranked en vivo. Las manos y las cartas boca abajo quedan ocultas.

Podés mandar un **zumbido** cada 10 segundos. Al recibirlo, el dispositivo vibra si tenés la vibración activada y usás Android o un navegador compatible.

También podés [jugar desde el navegador](https://mdallagata.github.io/joey-landing/jugar/) con la misma cuenta de Google. La versión web de esta tanda es la 0.1.15.

Entrá en **Online** con Google y configurá un nickname y una foto de perfil.

- **Partida normal** permite crear una sala o unirse con un código de seis letras. También podés invitar a un jugador a un duelo normal desde **Jugadores**.
- **Partida Ranked** busca rivales automáticamente. Las victorias elegibles dan una carta del set de Joey.
- **Jugadores** muestra a tus amigos primero y a los demás conectados después. Podés abrir su perfil para ver el ELO, su colección y el historial de partidas entre ustedes.
- **Invitaciones** permite aceptar o rechazar solicitudes de amistad. En el menú Online también ves quién está en línea o en duelo.

Se juega con tu mazo de campaña. El chat avisa cuando llega un mensaje y silencia el juego mientras escuchás una nota de voz.

## Reportar errores

[Contanos qué pasó](https://mdallagata.github.io/joey-landing/reportar.html). Escribí qué pasó, en qué versión jugabas y cómo se puede repetir.

## Compilar

El zip de Mac (`mac/joey_mac.zip`) trae el código fuente y `build_mac.sh` (necesita `brew install sdl3`).
