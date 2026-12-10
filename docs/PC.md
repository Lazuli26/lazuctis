# Lazuctis en PC

**Servidor:** `mcgraw-pointing.tun.ply.gg:47219` (solo está disponible con el equipo anfitrión encendido).
**Base exacta:** Sunrise `dev-2026-11-26-ba1f24e` (Minecraft 26.3). No uses otra Nightly ni los archivos del kit Android. Probado en Linux; Windows no se ha probado.

## Pasos

1. Descarga [`Lazuctis-PC.zip`](https://github.com/Lazuli26/lazuctis/releases/latest/download/Lazuctis-PC.zip) y extráelo.
2. En [Sunrise Launcher](https://github.com/sunrise-org/sunrise-launcher) prepara la base indicada y crea un **perfil separado** para Lazuctis. El launcher puede pedir una cuenta Microsoft con Minecraft Java para preparar e iniciar el cliente; el servidor no exige autenticación.
3. Copia los **18 `.smod`** de `mods/` a `sunrise-native-mods/` del perfil. `sunrise-mods.txt` es el preset para un perfil nuevo; si reutilizas un perfil, no sobrescribas tus preferencias.
4. Compila los mods nativos con **Native mods → Build** (o por CLI: `sunrise-launcher native-build --instance NOMBRE --trust-native-code`). Los mods nativos se ejecutan con tus permisos: usa esa opción solo para estos archivos y solo si confías en ellos. `SHA256SUMS` permite verificarlos.
5. Opcional: instala y activa `Lazuctis-Espanol.zip` en el perfil y elige **Español (México)**.
6. En **Multijugador** agrega la dirección del servidor y entra.

El servidor **exige Falling Trees**: si falta algún mod o la versión no coincide, no podrás entrar. Si dice que los mods no coinciden, revisa que los 18 estén activos y vuelve a compilar.

## El mundo

- El mundo es **nuevo** (diciembre de 2026) y usa el datapack **Terralith** para la generación de biomas. **No tienes que instalar Terralith en tu cliente**: lo aplica el servidor. Se comprobó entrando con clientes PC y Android sin tenerlo instalado.
- Reglas del servidor: **no pierdes el inventario al morir** (`keep_inventory`), **reapareces al instante** sin pantalla de muerte y **los mobs no destruyen el terreno** (los creepers no abren cráteres; esto también limita a otros mobs, como los endermen).
- En el spawn hay una Wayfarer Stone y, cerca, un cofre, un horno, un almacenamiento doble y un lobo domesticado migrados del mundo anterior.

No se distribuye el juego, mundos ni cuentas. Proyecto comunitario no oficial.

## Si ya tenías un kit anterior

Desde el 10 de diciembre de 2026 el servidor carga **18 mods**, con **Sophisticated Core `0.5.4-lazuctis.3`**, **Falling Trees `0.5.6-lazuctis.1`** y **Carry On `0.5.7-lazuctis.1`**. El servidor compara las versiones: sin esa versión no entras.

- **Kit v1.2.3** (o posterior): ya trae los 18 mods con Sophisticated Core `.3`; vuelve a importarlo.
- **Actualización a mano:** reemplaza `sophisticatedcore-0.5.4-lazuctis.2.smod` por [`sophisticatedcore-0.5.4-lazuctis.3.smod`](https://github.com/Lazuli26/lazuctis/releases/download/v1.2.2/sophisticatedcore-0.5.4-lazuctis.3.smod), añade `fallingtrees-0.5.6-lazuctis.1.smod` (obligatorio; hay una variante para cada plataforma, usa la de tu kit) y `better_inventory-1.0.3.smod` (solo cliente, opcional), y compila otra vez.
- Carry On `.1`: para levantar cofres y mobs basta agacharse y hacer clic derecho con las manos vacías (en táctil, agacharse y el botón de interacción secundaria); ya no hace falta mantener la tecla de Carry On.
- La `.3` de Sophisticated Core corrige un bloqueo al abrir almacenamientos de Sophisticated que también se daba en mundos locales.
