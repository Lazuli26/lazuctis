# Lazuctis en Android (ARM64)

**Servidor:** `mcgraw-pointing.tun.ply.gg:47219` (solo está disponible con el equipo anfitrión encendido). La [guía ilustrada](https://github.com/Lazuli26/lazuctis/releases/latest/download/Lazuctis-Android-guia.pdf) muestra los pasos con capturas (corresponde a v1.1.1: aún sin Falling Trees ni Better Inventory).

## Pasos

1. Instala [Starling Preview 7 oficial](https://github.com/starling-client/starling/releases/download/preview-2026.12.01/starling-preview-arm64-v8a.apk) (`0.9.0-preview.6b88e52b2b`; otra versión no podrá entrar).
2. Ábrelo → **Set up Starling** → **Microsoft** (si tienes Minecraft: Java Edition) u **Offline** con un nombre que nadie más use. Espera a que prepare el juego.
3. Descarga y extrae [`Lazuctis-Android.zip`](https://github.com/Lazuli26/lazuctis/releases/latest/download/Lazuctis-Android.zip) con la app Archivos.
4. Toca cada archivo de `mods/` (**18 `.smod`**) → **Starling Preview** → **Always**. Luego toca `Lazuctis-Espanol.starling`.
5. Abre Starling → **Play**. Verás avisos «Mod imported». Ve a **Mods → Compile → Compile**, espera y toca **Restart now**.
6. **Options → Resource Packs**: pasa Lazuctis-Espanol a la derecha. **Options → Language → Español (México)**.
7. **Multijugador → Agregar servidor**, escribe la dirección, **Aceptar** y **Entrar al servidor**.

El servidor **exige Falling Trees**: si dice que los mods no coinciden, revisa que los 18 estén activos y repite Compile → Restart now. Los mods nativos se ejecutan con los permisos de Starling: instálalos solo desde una fuente en la que confíes. `SHA256SUMS` permite verificar los archivos.

## El mundo

- El mundo es **nuevo** (diciembre de 2026) y usa el datapack **Terralith** para los biomas. **No instales Terralith en el teléfono**: lo aplica el servidor. Se comprobó entrando con clientes PC y Android sin tenerlo instalado.
- Reglas del servidor: **no pierdes el inventario al morir**, **reapareces al instante** sin pantalla de muerte y **los mobs no destruyen el terreno** (los creepers no abren cráteres; esto también limita a otros mobs, como los endermen).
- En el spawn hay una Wayfarer Stone y, cerca, un cofre, un horno, un almacenamiento doble y un lobo domesticado migrados del mundo anterior.

Si usas **Starling LazuliMod**, el origen «lazuctis» instala los mods nuevos solo; después Mods → Compile → Restart now.

No se distribuye el juego, mundos, APK modificadas ni cuentas. Proyecto comunitario no oficial.

## Si ya tenías un kit anterior

Desde el 10 de diciembre de 2026 el servidor carga **18 mods**, con **Sophisticated Core `0.5.4-lazuctis.3`**, **Falling Trees `0.5.6-lazuctis.1`** y **Carry On `0.5.7-lazuctis.1`**. El servidor compara las versiones: sin esa versión no entras.

- **Kit v1.2.3** (o posterior): ya trae los 18 mods con Sophisticated Core `.3`; vuelve a importarlo.
- **Actualización a mano:** reemplaza `sophisticatedcore-0.5.4-lazuctis.2.smod` por [`sophisticatedcore-0.5.4-lazuctis.3.smod`](https://github.com/Lazuli26/lazuctis/releases/download/v1.2.2/sophisticatedcore-0.5.4-lazuctis.3.smod), añade `fallingtrees-0.5.6-lazuctis.1.smod` (obligatorio; hay una variante para cada plataforma, usa la de tu kit) y `better_inventory-1.0.3.smod` (solo cliente, opcional), y compila otra vez.
- Carry On `.1`: para levantar cofres y mobs basta agacharse y hacer clic derecho con las manos vacías (en táctil, agacharse y el botón de interacción secundaria); ya no hace falta mantener la tecla de Carry On.
- La `.3` de Sophisticated Core corrige un bloqueo al abrir almacenamientos de Sophisticated que también se daba en mundos locales.
