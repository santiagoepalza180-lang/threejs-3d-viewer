# Three.js 3D Viewer

Demo web inicial: personaje cartoon 2D animado dentro de un escenario 3D con iluminación, sombras y cámara orbital.

## Ejecutar
- Publica `index.html` en GitHub Pages, o
- Usa un servidor local (por ejemplo `python -m http.server 8000`) porque el proyecto importa módulos ES desde CDN.

## Publicar con GitHub Pages
1. Crea un repositorio público nuevo llamado `threejs-3d-viewer`.
2. Sube `index.html` a la raíz del repositorio.
3. En Settings → Pages, selecciona Deploy from a branch, rama `main`, carpeta `/ (root)`.
4. Guarda y abre la URL que GitHub Pages te proporcione.

## Grabación
El botón Grabar utiliza `MediaRecorder` y descarga WebM si el navegador lo soporta. No promete MP4: la conversión a MP4 requiere un codificador compatible adicional. Para Android, prueba primero en Chrome actualizado.
