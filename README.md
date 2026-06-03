# Trace & Blob Tracker

Herramienta de tracking visual en tiempo real. Sube un video, detecta movimiento automáticamente o selecciona objetos manualmente, y aplica efectos de fragmento con tracking independiente por objeto.

## 🔗 Demo en vivo

**[Abrir en GitHub Pages →](https://TU_USUARIO.github.io/TU_REPO/)**

## Características

- Detección automática de movimiento por diferencia de frames
- Selección manual de objetos con clic y arrastra
- Tracking independiente por blob (NCC template matching en Web Workers)
- Fragmento copiado que sigue al objeto trackeado
- Fondo en blanco y negro con fragmento a color
- Efectos: trail, skeleton, heatmap, overlay
- Exportación en MP4 a resolución original

## Uso local

Descarga `index.html` y ábrelo directamente en Chrome o Edge — no requiere servidor ni instalación.

```bash
# O clona el repo
git clone https://github.com/TU_USUARIO/TU_REPO.git
cd TU_REPO
open index.html
```

## Publicar en GitHub Pages

1. Sube los archivos a un repositorio GitHub
2. Ve a **Settings → Pages**
3. En **Source** selecciona `main` branch, carpeta `/root`
4. Guarda — en ~1 minuto estará disponible en `https://TU_USUARIO.github.io/TU_REPO/`

## Notas técnicas

- Procesamiento de video a 1/4 de resolución para el diff de movimiento
- NCC tracker corre en pool de Web Workers (paralelo, sin bloquear el render)
- Exportación vía MediaRecorder API — MP4 en Chrome/Edge, WebM en Firefox
