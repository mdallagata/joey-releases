<div align="center">

[English](README.md) · **Español**

<img src="img/banner.es.svg" alt="Joey the Passion" width="100%">

# Joey the Passion: port nativo (beta pública)

Jugá de nuevo contra Joey, ahora en el celular, la compu o el navegador. Ganá cartas, armá tu mazo y desafiá a tus amigos online: tu partida te sigue a todos lados.

<a href="https://github.com/mdallagata/joey-releases/raw/main/joey.apk"><img alt="Android" src="https://img.shields.io/badge/Bajar%20para%20Android-3DDC84?style=for-the-badge&logo=android&logoColor=white"></a>
<a href="https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip"><img alt="Windows" src="https://img.shields.io/badge/Bajar%20para%20Windows-0078D4?style=for-the-badge"></a>
<a href="https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip"><img alt="Mac" src="https://img.shields.io/badge/Bajar%20para%20Mac-444444?style=for-the-badge&logo=apple&logoColor=white"></a>

<a href="https://mdallagata.github.io/joey-landing/jugar/"><img alt="Browser" src="https://img.shields.io/badge/Jugar%20en%20el%20navegador-E8912D?style=for-the-badge"></a>
<a href="https://discord.gg/F39Z9GmR7V"><img alt="Discord" src="https://img.shields.io/badge/Entr%C3%A1%20al%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>

**Última versión** · Android 2.05, Windows 190 y Joey.app 148

**[Cómo se instala](#instalación)** · [Novedades](changelog.es.txt) · [Página](https://mdallagata.github.io/joey-landing/) · [Reportar un error](https://mdallagata.github.io/joey-landing/reportar.html)

</div>

Port no oficial y gratuito, hecho por fans, de **Yu-Gi-Oh! Power of Chaos: Joey the Passion** (PC, 2004). Se reescribió en C con SDL3 a partir del estudio del ejecutable original. Está en beta pública: algunas animaciones pueden ser distintas del original. En iPhone, iPad y Linux se juega desde el navegador.

> **Este repo no incluye ningún archivo del juego original.** Para jugar necesitás tu propia copia de Joey the Passion para PC. De ahí salen `data.dat` (obligatorio) y `Voice.dat` (música y voces, opcional).
> Proyecto personal, sin fines de lucro y sin relación con Konami. Yu-Gi-Oh! y Power of Chaos son marcas de sus respectivos dueños.

## Índice

- [Qué tiene](#qué-tiene)
- [Instalación](#instalación): [Android](#android) · [Windows](#windows) · [Mac](#mac) · [iPhone, iPad, Linux](#iphone-ipad-linux-y-otros)
- [Imágenes en HD](#imágenes-en-hd-opcional)
- [Online](#online)
- [Comunidad](#comunidad)
- [Reportar errores](#reportar-errores)

## Qué tiene

**Para jugar solo**

- Campaña completa contra Joey, con niveles, rachas y premios de cartas.
- Las 350 cartas del set de Joey y las 146 del de Yugi, con sus efectos.
- Modo Torneo (al mejor de 3 contra Joey), rango del duelista y repeticiones.
- Duelos con mazo aleatorio o con los mazos invertidos.
- Terminá un duelo por día durante siete días y ganás un sobre con una carta.
- Joey comenta el duelo con su voz y sus frases originales.

**Online**

- Duelos privados y Ranked y torneos con amigos, con temporadas, revancha y varias partidas a la vez.
- Amigos, perfiles, rankings, chat, emojis y notas de voz.
- Duelos en vivo para mirar.
- Guardado en la nube con tu cuenta de Google: el mismo progreso en todos tus equipos.

**En tu pantalla**

- Duelo vertical y controles táctiles en el celular. En PC se juega como el original.
- 60 FPS, velocidad ajustable y gráficos y letras nítidos en Full HD, 2K y 4K, sin bordes negros en pantallas 16:9.
- ATK y DEF siempre a la vista en el campo.
- En castellano y en inglés, con el idioma de las voces aparte.
- Se actualiza solo.

## Instalación

**Antes de empezar:** buscá `data.dat` en la carpeta de tu copia del juego de PC. Si querés música y voces, buscá también `Voice.dat`. No vienen en la descarga.

En Windows y Mac podés jugar la campaña sin conexión y sin cuenta. Necesitás una cuenta de Google para jugar online, para guardar en la nube y para usar la versión de Android o la del navegador.

> **¿Te apareció un aviso al instalar?** Es normal: el juego no está en las tiendas, así que el celular o la compu no lo conocen. En cada sección está qué tocar. Bajalo solo de este repo o de la [página](https://mdallagata.github.io/joey-landing/).

### Android

Celular de 64 bits con Android 7 o posterior.

1. Copiá `data.dat` a la carpeta Descargas del celular, por cable USB o desde tu nube personal. `Voice.dat` y `hd.dat` son opcionales.
2. Bajá [joey.apk](https://github.com/mdallagata/joey-releases/raw/main/joey.apk) en el celular y abrilo.
3. Si el celular te lo pide, permití instalar desde el navegador. Si aparece Play Protect, tocá **Más detalles → Instalar de todas formas**.
4. Abrí el juego, tocá **Elegir archivos** y seleccioná los que copiaste.
5. Entrá con Google y tocá **Jugar**.

### Windows

1. Bajá [joey_windows.zip](https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip) y descomprimilo.
2. Abrí `joey.exe`. Si aparece «Windows protegió su PC», elegí **Más información → Ejecutar de todas formas**.
3. En el launcher, tocá **Elegir archivos** y seleccioná `data.dat` y, si los tenés, `Voice.dat` y `hd.dat`.
4. Hacé clic en **Jugar**. Para jugar online y guardar en la nube, entrá con Google.

Para actualizar, volvé a abrir `joey.exe` desde la misma carpeta.

### Mac

Chip Apple o Intel, macOS 11 o posterior.

1. Bajá [Joey.zip](https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip), descomprimilo y mové **Joey.app** a Aplicaciones.
2. Intentá abrirlo una vez. macOS avisa que no puede verificar al desarrollador. Entrá en **Ajustes del Sistema → Privacidad y seguridad** y tocá **Abrir igualmente**.
3. En el launcher, tocá **Elegir archivos** y seleccioná `data.dat` y los opcionales.
4. Hacé clic en **Jugar**. Para jugar online y guardar en la nube, entrá con Google.

### iPhone, iPad, Linux y otros

1. Abrí la [versión del navegador](https://mdallagata.github.io/joey-landing/jugar/) en Chrome, Safari o Edge.
2. Tocá **Elegir archivos** y seleccioná `data.dat`. `Voice.dat` y `hd.dat` son opcionales.
3. Entrá con Google y abrí el juego.

En iPhone podés instalarlo desde **Compartir → Agregar a inicio**.

## Imágenes en HD (opcional)

El juego puede usar imágenes de la interfaz en mayor resolución desde un archivo aparte, `hd.dat`. No se distribuye, porque lleva arte del juego original. Sin él, el juego se ve igual que siempre.

## Online

Los dos jugadores necesitan versiones compatibles. Si el juego te pide actualizar, hacelo antes de jugar.

- **Partida normal:** creá una sala, entrá con un código de seis letras o invitá a un amigo.
- **Ranked:** busca rival automáticamente y cuenta para el ELO. Si ganás, te llevás una carta. Si tenés el 90 % de las cartas o más, perder te cuesta una, nunca de las que usás en tus mazos.
- **Mazo aleatorio y Mazo invertido:** partidas rápidas con mazos que no elegís.
- **Jugadores:** amigos, perfiles, rankings e historial.
- **Duelos en vivo:** mirá partidas normales de tus amigos y cualquier Ranked. Las manos y las cartas boca abajo quedan ocultas.

## Comunidad

El [servidor de Discord](https://discord.gg/F39Z9GmR7V) es el lugar para encontrar con quién jugar, pedir ayuda con la instalación y proponer ideas.

## Reportar errores

[Contanos qué pasó](https://mdallagata.github.io/joey-landing/reportar.html): qué versión usabas y cómo se puede repetir. Necesitás una cuenta de Google. Los reportes son privados. También podés contarlo en [Discord](https://discord.gg/F39Z9GmR7V).
