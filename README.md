# Mi Semana (PWA)

App personal de horario semanal con seguimiento de estados (rojo / amarillo / verde claro / verde oscuro) y hábitos diarios. Un solo archivo HTML/CSS/JS, sin librerías. Los datos viven en el `localStorage` del dispositivo; nada se envía a ningún servidor.

**App:** https://20194008g.github.io/mi-semana/

## Instalarla en el celular

1. Abre la URL en el navegador del celular.
2. Android (Chrome): menú ⋮ → **Agregar a la pantalla principal** / **Instalar app**.
3. iPhone (Safari): botón Compartir → **Agregar a pantalla de inicio**.

Una vez instalada funciona sin internet (service worker con caché).

## Estructura

- `index.html` — la app completa (copia de `mi-semana.html` del proyecto local).
- `manifest.webmanifest` — metadatos de instalación (nombre, íconos, colores).
- `sw.js` — service worker: red primero con respaldo en caché.
- `icons/` — íconos PNG generados (192, 512, maskable, apple-touch 180).

## Cómo actualizar

En el proyecto local, editar `mi-semana.html`, luego:

```bash
cp mi-semana.html pwa/index.html
cd pwa && git add -A && git commit -m "Actualizar app" && git push origin main gh-pages
```

(`gh-pages` es la rama que sirve GitHub Pages; se mantiene igual a `main`.)
