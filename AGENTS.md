# Reglas para quien publique en este repo

Este repo solo tiene los paquetes publicados. El código está en el repo privado `joey-port`, y sus reglas completas están en su `AGENTS.md`.

1. `git pull` antes de tocar nada.
2. Publicá solo paquetes armados desde `main` de `joey-port` ya pusheado. Si el código de lo que vas a publicar no está en `joey-port`, no lo publiques: subí primero el código.
3. En el mensaje del commit indicá la versión y el commit de `joey-port` desde el que se armó.
4. El número de versión es siempre el siguiente al publicado, sin saltear ni reservar: mirá `version.txt`, `windows/version.txt` y `mac/app/version.txt` justo antes de armar. Publica uno solo por vez, avisando en `COORDINACION.md` de `joey-port`.
5. Actualizá `changelog.txt` (inglés) y `changelog.es.txt` (castellano) con cada versión. Los nombres de archivo van en inglés (pedido del usuario, 1/1/2027).
   Las versiones instaladas hasta la 2.01 leen los nombres viejos: después de cada cambio, `cp changelog.txt novedades_en.txt; cp changelog.es.txt novedades.txt; cp notifications.json avisos.json`. Los tres viejos se borran cuando casi nadie use la 2.01 o anterior.
6. Nunca subas código fuente ni símbolos (`.pdb`): el paquete de Mac para compilar se sacó el 30/12/2026 (pedido del usuario). Tampoco archivos del juego (`data.dat`, `Voice.dat`, `hd.dat`) ni código fuera de los paquetes.
