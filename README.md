# Joey the Passion — port nativo (beta cerrada)

Port no oficial y hecho por fans de **Yu-Gi-Oh! Power of Chaos: Joey the Passion** (PC, 2004) para **Android, Mac y Windows**.
El juego se reescribió en C con SDL3 a partir del estudio del ejecutable original: misma interfaz, mismas reglas y la misma IA de Joey, ahora también en el celular.

> ⚠️ **Este repo no incluye ningún archivo del juego.** Para jugar necesitás tu propia copia original de Joey the Passion, de donde salen `data.dat` (obligatorio) y `Voice.dat` (voces, opcional).
> Proyecto personal, sin fines de lucro y sin relación con Konami. Yu-Gi-Oh! y Power of Chaos son marcas de sus respectivos dueños.

**Estado:** beta cerrada · Progreso en vivo: https://claude.ai/artifact/5VXPCAg4x2GyAfd2EjpMxq

## Qué tiene

- Campaña completa contra Joey con su IA original, niveles, rachas y premios de cartas.
- Las 350 cartas del set de Joey con sus efectos.
- Duelo vertical y controles táctiles en el celular; en PC se ve y se juega como el original.
- Guardado en la nube (cuenta de Google): la misma partida en el celular, la Mac y la PC.
- Online básico por código entre dos jugadores (en prueba).
- Se actualiza solo en las tres plataformas.

## Instalación

### Android
1. Bajá el APK: [joey.apk](https://github.com/mdallagata/joey-releases/raw/main/joey.apk)
2. Abrilo y aceptá instalar apps de origen desconocido si el celular lo pide.
3. Abrí **Joey the Passion**: en el launcher tocá importar archivos y elegí `data.dat` (y `Voice.dat` si lo tenés). Pasalos antes al celular desde tu copia del juego.
4. Opcional: iniciá sesión con Google para guardar en la nube y jugar online.

### Windows
1. Bajá [joey_windows.zip](https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip) y descomprimilo.
2. Copiá `data.dat` (y `Voice.dat`) de tu copia del juego a la carpeta `datos`.
   En una instalación típica están en `C:\Program Files (x86)\KONAMI\Yu-Gi-Oh! Power of Chaos JOEY THE PASSION\`.
3. Doble clic en `joey.exe` (se actualiza solo). Si Windows muestra "Windows protegió su PC": **Más información → Ejecutar de todas formas**.

### Mac (chip Apple o Intel, macOS 11+)
1. Bajá [Joey.zip](https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip), descomprimilo y arrastrá **Joey.app** a Aplicaciones.
2. La primera vez macOS avisa que no puede verificar al desarrollador: **Configuración del Sistema → Privacidad y seguridad → Abrir igual**.
3. Al abrirla te pide `data.dat` de tu copia del juego (y copia `Voice.dat` si está en la misma carpeta).

## Online (en prueba)

Desde el título: **ONLINE** → la primera vez elegís un nickname → **Crear partida** te da un código de 6 letras para pasarle a tu rival, que entra con **Unirse**. Las partidas son por turnos: cuando le toca al otro aparece "Esperando al rival" con un botón para actualizar. Se juega con el mazo inicial de la campaña y no da premios.

## Reportar errores

Abrí un [issue](https://github.com/mdallagata/joey-releases/issues) contando qué pasó, en qué plataforma y qué versión (se ve en el launcher y en la esquina del título). Una captura ayuda mucho.

## Compilar

El zip de Mac (`mac/joey_mac.zip`) trae el código fuente y `build_mac.sh` (necesita `brew install sdl3`).
