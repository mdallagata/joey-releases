# Reglas para quien publique en este repo

Este repo solo tiene los paquetes publicados. El código está en el repo privado `joey-port`, y sus reglas completas están en su `AGENTS.md`.

1. `git pull` antes de tocar nada.
2. Publicá solo paquetes armados desde `main` de `joey-port` ya pusheado. Si el código de lo que vas a publicar no está en `joey-port`, no lo publiques: subí primero el código.
3. En el mensaje del commit indicá la versión y el commit de `joey-port` desde el que se armó.
4. El número de versión es siempre el siguiente al publicado, sin saltear ni reservar: mirá `version.txt`, `windows/version.txt` y `mac/app/version.txt` justo antes de armar. Publica uno solo por vez, avisando en `COORDINACION.md` de `joey-port`.
5. Actualizá `novedades.txt` con cada versión de Android.
6. Nunca subas código fuente ni símbolos (`.pdb`): el paquete de Mac para compilar se sacó el 30/12/2026 (pedido del usuario). Tampoco archivos del juego (`data.dat`, `Voice.dat`, `hd.dat`) ni código fuera de los paquetes.
