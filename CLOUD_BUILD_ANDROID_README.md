# Compilación en la nube (sin PC)

Este proyecto incluye un flujo de GitHub Actions para intentar compilar el FAP con el SDK de firmware 1.5.1.

## Pasos desde Android
1. En GitHub crea un repositorio nuevo (puede ser privado).
2. Sube el contenido de esta carpeta al repositorio, conservando las carpetas y archivos.
3. Abre la pestaña **Actions** del repositorio y habilita GitHub Actions si GitHub lo solicita.
4. Entra en **Build TV Remote FZ for Flipper Zero** y pulsa **Run workflow**. También se ejecuta al subir cambios a `main` o `master`.
5. Cuando termine, abre la ejecución y descarga el artefacto **TV-Remote-FZ-AutoScan-FAP**.

## Importante
- El flujo usa la acción oficial de uFBT y solicita el SDK de la rama `1.5.1`.
- La compilación aún no se ha ejecutado. El FAP solo existirá si GitHub Actions termina correctamente.
- Si el SDK de la rama `1.5.1` ya no está disponible o el código presenta errores de compilación, la ejecución fallará y habrá que corregir el log.
- El FAP resultante no ha sido probado en hardware.
