# Coordinación de Ambulancias (5 unidades)

Aplicación web estática (PWA) para revisión pre-turno, verificación normativa y control operativo integrado de 5 ambulancias (`AMB-01` a `AMB-05`).

## Contenido del repositorio
- `index.html`: Aplicación completa (checklist pre-turno, 6 bloques normativos, hoja de cálculo editable integrada y panel de resumen).
- `manifest.json`: Configuración PWA para añadir como acceso directo en móviles.
- `sw.js`: Service Worker para caché básica y apertura rápida sin conexión.
- `assets/icon-192.png` y `assets/icon-512.png`: Iconos del acceso directo.
- `.gitignore`: Exclusiones básicas.

## Publicación en GitHub Pages
1. Sube todos los archivos y la carpeta `assets/` a la rama `main` de tu repositorio.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch** → rama `main` / carpeta `/(root)` y guarda.
4. Abre la URL HTTPS generada en los 5 teléfonos móviles y pulsa **Añadir a pantalla de inicio**.

## Notas de uso
- Los datos se guardan automáticamente en el navegador del dispositivo (`localStorage`).
- Desde la pestaña **Hoja Integrada** puedes revisar `Hoy_Flota`, editar las pestañas `AMB-01` a `AMB-05` y exportar el registro en **CSV** o copiarlo para Google Sheets.
