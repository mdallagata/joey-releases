### [English](README.md) · Español

# Joey the Passion: port nativo (beta pública)

Port no oficial, hecho por fans, de **Yu-Gi-Oh! Power of Chaos: Joey the Passion** (PC, 2004) para **Android, Windows y Mac**. En iPhone, iPad, Linux o cualquier otra computadora podés [jugarlo en el navegador](https://mdallagata.github.io/joey-landing/jugar/), sin instalar nada.
El juego se reescribió en C con SDL3 a partir del estudio del ejecutable original. Sigue en beta: algunas animaciones pueden ser distintas del original.

> **Este repo no incluye ningún archivo del juego original.** Para jugar necesitás tu propia copia de Joey the Passion para PC. De ahí salen `data.dat` (obligatorio) y `Voice.dat` (música y voces, opcional).
> Proyecto personal, sin fines de lucro y sin relación con Konami. Yu-Gi-Oh! y Power of Chaos son marcas de sus respectivos dueños.

**Última versión** · Android 2.01, Windows 186 y Joey.app 144

[Novedades](novedades.txt) · [Página](https://mdallagata.github.io/joey-landing/) · [Reportar un error](https://mdallagata.github.io/joey-landing/reportar.html)

**💬 [Entrá al Discord](https://discord.gg/F39Z9GmR7V)** para encontrar rivales, pedir ayuda y enterarte de las versiones nuevas.

## Índice

- [Qué tiene](#qué-tiene)
- [Instalación](#instalación): [Android](#android) · [Windows](#windows) · [Mac](#mac)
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

Tené a mano `data.dat`, de tu copia de PC. Si querés música y voces, buscá también `Voice.dat`.

En Windows y Mac podés jugar la campaña sin conexión y sin cuenta. Necesitás una cuenta de Google para jugar online, para guardar en la nube y para usar la versión de Android o la del navegador.

### Android

Celular de 64 bits con Android 7 o posterior.

1. Bajá [joey.apk](https://github.com/mdallagata/joey-releases/raw/main/joey.apk).
2. Abrilo y aceptá instalar apps de origen desconocido si el celular lo pide.
3. Pasá `data.dat` de tu copia de PC al celular. `Voice.dat` y `hd.dat` son opcionales.
4. Abrí el juego, tocá **Elegir archivos** y seleccionalos.
5. Entrá con Google.

### Windows

1. Bajá [joey_windows.zip](https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip) y descomprimilo.
2. Abrí `joey.exe`. Si aparece «Windows protegió su PC», elegí **Más información → Ejecutar de todas formas**.
3. En el launcher, tocá **Elegir archivos** y seleccioná `data.dat` y, si los tenés, `Voice.dat` y `hd.dat`.

Para actualizar, volvé a abrir `joey.exe` desde la misma carpeta.

### Mac

Chip Apple o Intel, macOS 11 o posterior.

1. Bajá [Joey.zip](https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip), descomprimilo y mové **Joey.app** a Aplicaciones.
2. La primera vez, macOS avisa que no puede verificar al desarrollador. Entrá en **Configuración del Sistema → Privacidad y seguridad → Abrir igual**.
3. En el launcher, tocá **Elegir archivos** y seleccioná `data.dat` y los opcionales.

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
