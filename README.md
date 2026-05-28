# 🚀 Tutorial: Guía de Comandos para Despliegue de Infraestructura IA

## 📌 Descripción

Esta guía documenta el proceso completo para desplegar un pipeline de procesamiento de video con intercambio facial utilizando:

* Python 3
* InsightFace
* ONNX Runtime
* OpenCV
* FFmpeg

El sistema ejecuta inferencia sobre CPU y genera un video final con audio multiplexado automáticamente.

---

# 🧱 Requisitos Previos

* Servidor Ubuntu 20.04+ / Debian
* Acceso SSH
* Python 3 instalado
* Recursos multimedia:

  * `origen.jpg`
  * `destino.mp4`

---

# 🔐 Bloque A: Conexión y Preparación del Sistema

## Conexión SSH desde tu máquina local

### Windows CMD / PowerShell / Mac Terminal

```bash
ssh usuarioia@20.84.107.37
```

---

## Actualización del sistema e instalación de dependencias

```bash
sudo apt update && sudo apt install -y python3-pip python3-venv ffmpeg libgl1-mesa-glx libglib2.0-0 wget
```

### Dependencias instaladas

| Paquete         | Función                      |
| --------------- | ---------------------------- |
| python3-pip     | Gestión de paquetes Python   |
| python3-venv    | Entornos virtuales           |
| ffmpeg          | Procesamiento de video/audio |
| libgl1-mesa-glx | Soporte OpenCV               |
| libglib2.0-0    | Dependencia gráfica          |
| wget            | Descarga de archivos         |

---

# 🧪 Bloque B: Aislamiento del Entorno e Instalación de Motores

## Crear entorno virtual

```bash
python3 -m venv ~/entorno-ia
```

---

## Activar entorno virtual

```bash
source ~/entorno-ia/bin/activate
```

---

## Instalar stack matemático compatible

```bash
pip install "numpy<2" opencv-python-headless insightface==0.7.3 onnxruntime
```

### Componentes instalados

| Librería               | Uso                             |
| ---------------------- | ------------------------------- |
| numpy                  | Operaciones matemáticas         |
| opencv-python-headless | Procesamiento de imágenes/video |
| insightface            | Detección e intercambio facial  |
| onnxruntime            | Ejecución de modelos IA         |

---

# 📦 Bloque C: Inyección de Modelos desde Servidores Seguros

## Crear directorio oficial de caché

```bash
mkdir -p ~/.insightface/models/
```

---

## Descargar modelo detector `Buffalo_L`

```bash
wget -O ~/.insightface/models/buffalo_l.zip https://github.com/deepinsight/insightface/releases/download/v0.7/buffalo_l.zip
```

---

## Descargar modelo intercambiador `Inswapper_128`

```bash
wget -O ~/.insightface/models/inswapper_128.onnx "https://github.com/facefusion/facefusion-assets/releases/download/models-3.0.0/inswapper_128.onnx"
```

---

# 🧠 Bloque D: Código Orquestador (`clonador.py`)

## Crear archivo

```bash
nano ~/clonador.py
```

---

## Pegar el siguiente código

```python
import os
import cv2
import insightface
from insightface.app import FaceAnalysis

print("\n--> [INICIO] Iniciando Motores de Inferencia...")
app = FaceAnalysis(name='buffalo_l', providers=['CPUExecutionProvider'])
app.prepare(ctx_id=0, det_size=(640, 640))

model_path = os.path.expanduser('~/.insightface/models/inswapper_128.onnx')
swapper = insightface.model_zoo.get_model(model_path, providers=['CPUExecutionProvider'])

print("--> [PROCESO] Cargando recursos multimedia...")
img_origen = cv2.imread(os.path.expanduser('~/origen.jpg'))
caras_origen = app.get(img_origen)

if not caras_origen:
    print("Error crítico: No se detectó rostro en origen.jpg")
    exit()

cara_origen = caras_origen[0]

video_path = os.path.expanduser('~/destino.mp4')
video_captura = cv2.VideoCapture(video_path)

fps = video_captura.get(cv2.CAP_PROP_FPS)

width = int(video_captura.get(cv2.CAP_PROP_FRAME_WIDTH))
height = int(video_captura.get(cv2.CAP_PROP_FRAME_HEIGHT))

total_frames = int(video_captura.get(cv2.CAP_PROP_FRAME_COUNT))

video_salida = cv2.VideoWriter(
    os.path.expanduser('~/resultado.mp4'),
    cv2.VideoWriter_fourcc(*'mp4v'),
    fps,
    (width, height)
)

print(f"--> [EJECUCIÓN] Procesando {total_frames} fotogramas secuenciales...")

num_frame = 0

while True:
    ret, frame = video_captura.read()

    if not ret:
        break

    caras_destino = app.get(frame)

    for cara_destino in caras_destino:
        frame = swapper.get(
            frame,
            cara_destino,
            cara_origen,
            paste_back=True
        )

    video_salida.write(frame)

    num_frame += 1

    if num_frame % 50 == 0 or num_frame == total_frames:
        print(f"Progreso: {num_frame}/{total_frames} frames calculados.")

video_captura.release()
video_salida.release()

print("--> [FIN] Pipeline de video cerrado. Archivo intermedio generado.")
```

---

# 🎬 Bloque E: Ejecución y Post-Procesamiento

## Ejecutar el pipeline de intercambio facial

```bash
python3 ~/clonador.py
```

---

## Multiplexar audio original con FFmpeg

```bash
ffmpeg -i ~/resultado.mp4 -i ~/destino.mp4 -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 ~/resultado_final.mp4
```

---

# 📁 Archivos Esperados

| Archivo             | Descripción               |
| ------------------- | ------------------------- |
| origen.jpg          | Imagen fuente del rostro  |
| destino.mp4         | Video objetivo            |
| resultado.mp4       | Video procesado sin audio |
| resultado_final.mp4 | Video final con audio     |

---

# ⚠️ Problemas Comunes

## No se detecta rostro

Verifica que:

* `origen.jpg` tenga un rostro visible
* La imagen tenga buena iluminación
* El rostro no esté parcialmente oculto

---

## Error con ONNX Runtime

Reinstalar dependencias:

```bash
pip install --force-reinstall onnxruntime insightface
```

---

## Video sin audio

Ejecutar nuevamente el comando FFmpeg asegurando que `destino.mp4` contenga pista de audio válida.

---

# 🛠️ Recomendaciones

* Ejecutar dentro del entorno virtual siempre
* Usar videos MP4 H264
* Mantener suficiente espacio en disco
* Procesar videos cortos para pruebas iniciales

---

# 📜 Licencia

Uso educativo y experimental.

Verifica las licencias oficiales de:

* InsightFace
* ONNX Runtime
* OpenCV
* FFmpeg

---

# ✅ Resultado Final

Al finalizar correctamente obtendrás:

```bash
~/resultado_final.mp4
```

Video procesado con:

* Intercambio facial
* Audio original preservado
* Pipeline completo automatizado
