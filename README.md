# Diagnóstico de Enfermedades de la Mazorca de Cacao (versión web)

Versión en línea del proyecto. El modelo **YOLOv8 de clasificación** entrenado por mí (50 épocas) corre **directamente en el navegador** con ONNX Runtime Web, sin servidor ni Python.

Clasifica una foto de mazorca de cacao como:

- **Sana** (`healthy`)
- **Pudrición negra** (`black_pod_rot`)
- **Barrenador de la mazorca** (`pod_borer`)

Curso: Inteligencia Artificial – Universidad de Huánuco.

> La versión con Python + Flask (para correr de forma local) está en el repositorio [cacao-diagnostico](https://github.com/Eduard0xyz/cacao-diagnostico).

## Archivos

```
cacao-diagnostico-web/
├── index.html     ← página web (PC y celular)
└── modelo.onnx    ← modelo entrenado (best.pt convertido a ONNX)
```

## Cómo funciona

1. La página carga `modelo.onnx` con la librería **ONNX Runtime Web**.
2. La foto se recorta al centro y se reduce a **224 × 224** píxeles (el tamaño con el que se entrenó).
3. El modelo devuelve el porcentaje de cada clase y se muestra la clase con mayor porcentaje y una recomendación de manejo.

Todo el análisis ocurre en el mismo celular o computadora: las fotos no se envían a ningún servidor.

## Usar

- **Tomar foto**: abre la cámara trasera del celular.
- **Subir foto**: elige una imagen de la galería o de la PC.
- **Iniciar Cámara**: análisis en vivo con la cámara.

## Publicar en GitHub Pages

En el repositorio: **Settings → Pages → Branch: `main` / `(root)` → Save**.
A los minutos queda disponible en `https://eduard0xyz.github.io/cacao-diagnostico-web/`.

## Cómo se convirtió el modelo

```python
from ultralytics import YOLO
YOLO("best.pt").export(format="onnx", imgsz=224, simplify=True, opset=12)
```
