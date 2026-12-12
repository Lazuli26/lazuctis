# Lazuctis en PC

**Servidor:** `mcgraw-pointing.tun.ply.gg:47219` (cuando el anfitrión está encendido). **Base:** Sunrise `dev-2026-12-02-814d486` (Minecraft 26.3).

## Windows

1. Descarga el [lanzador Lazuctis](https://github.com/Lazuli26/lazuctis/releases/latest/download/Lazuctis-Offline-Windows.zip). Para actualizarlo, extrae los archivos encima de la carpeta anterior y acepta reemplazarlos; conserva la carpeta `datos/`.
2. Abre `Lazuctis.bat`, introduce tu nombre, deja activada la actualización automática y pulsa Jugar. La primera vez instalará y preparará la base nueva y compilará los mods; puede tardar varios minutos.
3. Si participaste en la prueba y elegiste una etiqueta específica, ejecuta `Lazuctis.bat --kit latest` antes de iniciar normalmente.

El flujo de descarga y compilación se probó en Linux con el launcher equivalente; la ejecución completa en Windows real aún no está verificada.

## Instalación manual en Sunrise Launcher

Descarga el [kit PC](https://github.com/Lazuli26/lazuctis/releases/latest/download/Lazuctis-PC.zip) y sigue su `LEEME.md`: prepara la base indicada, instala los **19 `.smod`** en un perfil separado y compila. Respeta especialmente `mod.jei:false`, `mod.geckolib:false` y `mod.sunrise_inventory:true`. El paquete de español contiene las guías GuideME.

Los mods nativos se ejecutan con tus permisos: instala solo archivos de confianza y verifica las sumas SHA-256. El servidor aplica Terralith; no hace falta instalarlo en el cliente. El paquete no incluye el juego, cuentas ni mundos.
