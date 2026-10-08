# Portal JVS

Página de entrada del **Portal de aplicaciones de JVS Asesoría Empresarial, Contable y Financiera**.

No contiene el portal: lo abre a pantalla completa desde Google Apps Script y le da a la
pantalla de inicio del celular su ícono y su nombre («Portal JVS»).

## Instalar en el iPhone
1. Abre la dirección de esta página en **Safari**.
2. Toca **Compartir** › **Agregar a pantalla de inicio**.
3. Deja el nombre «Portal JVS» y toca **Agregar**.

## Si cambia la dirección del portal
Solo cambia la línea `var PORTAL = '…'` en `index.html`.
Si publicas con *Gestionar implementaciones › Editar › Nueva versión*, la dirección no cambia.

## Archivos
| Archivo | Para qué |
|---|---|
| `index.html` | Pantalla de entrada y el portal a pantalla completa |
| `apple-touch-icon.png` | Ícono del iPhone y iPad (180 × 180) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Íconos para Android y Chrome |
| `favicon.ico`, `favicon-32.png` | Ícono de la pestaña |
| `jvs-crema.svg` | Monograma JVS en vector, para la pantalla de entrada |
| `manifest.webmanifest` | Nombre, colores e íconos de la app |
