# Joey the Passion — port nativo (beta cerrada)

Port no oficial y hecho por fans de **Yu-Gi-Oh! Power of Chaos: Joey the Passion** (PC, 2004) para **Android, Mac y Windows**.
El juego se reescribió en C con SDL3 a partir del estudio del ejecutable original: la beta todavía tiene diferencias de lógica y animaciones respecto al original.

> ⚠️ **Este repo no incluye ningún archivo del juego.** Para jugar necesitás tu propia copia original de Joey the Passion, de donde salen `data.dat` (obligatorio) y `Voice.dat` (voces, opcional).
> Proyecto personal, sin fines de lucro y sin relación con Konami. Yu-Gi-Oh! y Power of Chaos son marcas de sus respectivos dueños.

**Estado:** beta cerrada · Progreso en vivo: https://mdallagata.github.io/joey-landing/

**Actualización del 14 de diciembre** · Android 0.46, Windows 36, Joey.app 21 y paquete Mac 42. En Android usá «Elegir archivos del juego» para importar varios archivos juntos sin dar acceso a todo el almacenamiento. Para jugar se requiere conexión al iniciar y una cuenta de Google. Usá la misma cuenta de tu partida. Para jugar online, ambos deben actualizar y crear una sala nueva. Los duelos anteriores sin mazos guardados son incompatibles.

[Reportar un error](https://github.com/mdallagata/joey-landing/issues/new?template=error.md) · Los informes son públicos. No compartas datos personales ni códigos de partida.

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
- Online con dos modos: Ranked (rival al azar, cuenta para el ranking y al ganar te llevás una copia de una carta del rival) y Normal (con amigos, sin nada en juego).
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
3. Abrí **Joey the Passion**: en el panel tocá **Copiar data.dat / Voice.dat / hd.dat** y elegí `data.dat` (obligatorio) y, si los tenés, `Voice.dat` y `hd.dat`. Pasalos antes al celular desde tu copia del juego: el panel los busca en Descargas, WhatsApp y Telegram.
4. Iniciá sesión con Google para jugar. Se necesita conexión al entrar.

### Windows
1. Bajá [joey_windows.zip](https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip) y descomprimilo.
2. Copiá `data.dat` (y, si los tenés, `Voice.dat` y `hd.dat`) a la carpeta `datos`.
   En una instalación típica están en `C:\Program Files (x86)\KONAMI\Yu-Gi-Oh! Power of Chaos JOEY THE PASSION\`.
3. Doble clic en `joey.exe` (se actualiza solo). Si Windows muestra "Windows protegió su PC": **Más información → Ejecutar de todas formas**.

### Mac (chip Apple o Intel, macOS 11+)
1. Bajá [Joey.zip](https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip), descomprimilo y arrastrá **Joey.app** a Aplicaciones.
2. La primera vez macOS avisa que no puede verificar al desarrollador: **Configuración del Sistema → Privacidad y seguridad → Abrir igual**.
3. Al abrirla te pide `data.dat` de tu copia del juego (y copia `Voice.dat` y `hd.dat` si están en la misma carpeta). `hd.dat` también se puede agregar después desde el lanzador del juego.

## Imágenes en alta resolución (opcional)

El juego puede usar las imágenes de la interfaz reescaladas x2 con IA (estilo anime): menús, tablero, efectos, retratos. Van en un archivo aparte, `hd.dat`, que **cada uno genera con su propia copia del juego** (no se distribuye, porque es arte del original). Sin `hd.dat` el juego se ve igual que siempre.

La herramienta que arma `hd.dat` a partir de tu `data.dat` (usa [Real-ESRGAN ncnn](https://github.com/xinntao/Real-ESRGAN), ~144 MB con todas las cartas) viene en el zip de Mac (`herramientas/hd/armar_hd.sh`, necesita ImageMagick). Después se copia junto a `data.dat`.

## Online (en prueba)

Desde el título: **ONLINE** → la primera vez elegís un nickname (único) y después:
- **Partida rápida**: te junta con otro jugador que esté buscando.
- **Amigos**: agregás gente desde **Rankings** o por su nick, y con **Invitar** le llega la invitación para aceptarla. Sin códigos.
- **Crear partida / Unirse**: el código de 6 letras sigue funcionando.

Las partidas son por turnos y se actualizan solas apenas juega el rival. Hay revancha al terminar, rendición, y una partida sin jugadas por 24 h se cierra. Se juega con el mazo inicial de la campaña y no da premios.

## Reportar errores

Abrí un [issue](https://github.com/mdallagata/joey-releases/issues) contando qué pasó, en qué plataforma y qué versión (se ve en el launcher y en la esquina del título). Una captura ayuda mucho.

## Compilar

El zip de Mac (`mac/joey_mac.zip`) trae el código fuente y `build_mac.sh` (necesita `brew install sdl3`).
