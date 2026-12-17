# Expediente Mesario #01 — carta estilo Outlast

Experiencia web de un solo archivo (`index.html`): sin dependencias que instalar. Solo usa Google Fonts (con tipografías locales de respaldo: Courier New / Segoe Script).

## Publicar en GitHub Pages
1. Crea un repositorio en github.com (por ejemplo `mesario`) y súbele `index.html`, `.nojekyll` y este README (botón *Add file → Upload files*).
2. Ve a **Settings → Pages**.
3. En *Build and deployment* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y pulsa **Save**.
4. En 1–2 minutos aparece el enlace: `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`. Ábrelo desde tu móvil antes de compartirlo.

## Editar la carta
El texto está en `index.html`, en HTML plano dentro de las dos secciones `<section class="sheet">`.

## Notas
- El sonido (Web Audio) solo empieza tras tocar la pantalla inicial; hay un botón SONIDO ON/OFF.
- Respeta `prefers-reduced-motion` y pausa los efectos cuando la pestaña está oculta.
- Recreación original inspirada en el lenguaje visual de Outlast; no usa assets del juego ni es un producto oficial de Red Barrels.
