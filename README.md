# BIM — Conceptos Clave (sitio estático)

Este paquete contiene una **página web estática** con los conceptos esenciales de la metodología **BIM** (ISO 19650, CDE, BEP, LOIN/LOD, roles, dimensiones, interoperabilidad, coordinación, entregables, clasificación y flujo).

## Contenido
- `index.html` — Página única, responsive, con búsqueda y botón **Exportar PDF**. Usa Tailwind por CDN (no requiere build).
- `.nojekyll` — Permite que GitHub Pages sirva archivos tal cual.
- `iframe-snippet.txt` — Snippet listo para embeber en otros sitios.

## Publicar en GitHub Pages
1. Crea un repositorio, por ejemplo `bim-conceptos`.
2. Sube estos archivos (`index.html`, `.nojekyll`, `README.md`, `iframe-snippet.txt`) a la rama `main`.
3. Ve a **Settings → Pages**, elige *Deploy from a branch*, Branch `main` y carpeta `/ (root)`.
4. Tu sitio quedará disponible en una URL similar a: `https://TU_USUARIO.github.io/bim-conceptos/`.

## Incrustar en otro sitio (Wix / Google Sites / LMS)
Copia el contenido de `iframe-snippet.txt` y reemplaza `TU_USUARIO` por tu usuario de GitHub.

---

> Sugerencias de personalización: puedes editar los textos de cada sección, añadir logotipos o anexar enlaces a normas locales y guías de tu organización.
