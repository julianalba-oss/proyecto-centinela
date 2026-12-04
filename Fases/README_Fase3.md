[⬅️ Volver al README principal](../README.md)

## Fase 3 · Flujo de datos y despliegue

Industrialización de la rama visual del proyecto **Centinela del Café** para que corra sin conexión en una tablet de campo. Se clasifica una hoja como **sana** o con **roya** (RoCoLe) con una ResNet-18, y se deja el pronóstico de humedad (GRU, con datos de NASA POWER) detrás de una API opcional.

**Autores:** Julián Alba, Andrea Olarte, Angie Rojas · Profundización I: Redes Neuronales (EA-N-F-004), Maestría en Ciencia de Datos, Universidad Santo Tomás.

> Las cifras de memoria y de calidad provienen de una sola corrida en Google Colab gratuito (GPU Tesla T4, 14,6 GB de VRAM, 12,7 GB de RAM), con una semilla de entrenamiento. Las cifras de tiempo (imágenes por segundo, segundos por época y latencia) varían entre ejecuciones; aquí se reportan las del cuaderno entregado.

### Datos

- 1.393 fotos de 390 plantas: 791 sanas y 602 con roya (niveles 1 a 4). Se excluye el ácaro rojo porque esta fase es binaria.
- Partición de la Fase 1, por planta y por grupos de fotos duplicadas (semilla 42), sin plantas en más de una partición: entrenamiento 975, validación 207 y prueba 211 fotos.
- Las fotos se redimensionan una vez a 256 px y se organizan en carpetas `train/`, `val/` y `test/`.

### Pipeline de datos

El mismo flujo se implementó en PyTorch (`DataLoader`) y en `tf.data`, con cinco aumentos (recorte aleatorio, giro horizontal, giro vertical, rotación de ±20° y color) y **CutMix**.

| Pipeline | Imágenes/s (2.ª pasada) | Aceleración |
|---|---|---|
| PyTorch básico | 99,5 | 1,00× |
| PyTorch optimizado (caché, workers, prefetch) | 136,9 | **1,38×** |
| tf.data básico | 79,5 | 1,00× |
| tf.data optimizado (caché, prefetch, AUTOTUNE) | 144,1 | **1,81×** |

### Entrenamiento en GPU

ResNet-18 preentrenada en ImageNet, 15 épocas, lote de 64, AdamW, precisión mixta (FP16), puntos de control cada 5 épocas con reanudación. Mejor época: la 8 (AUC de validación 0,978).

| Precisión | Memoria pico | Lote máximo | Segundos por época |
|---|---|---|---|
| FP32 | 1.614 MB | 512 | 9,2 |
| Mixta (FP16) | 1.010 MB (−37 %) | 1.024 | 8,6 |

La precisión mixta ahorró memoria, **pero no mostró una ganancia de velocidad demostrada** (8,6 s frente a 9,2 s por época en la última corrida; 10,0 s frente a 9,2 s en una previa). El error de memoria (OOM) se provocó a propósito al buscar el lote máximo y se recuperó capturando `torch.cuda.OutOfMemoryError`, liberando caché y reduciendo el lote; el entrenamiento principal no tuvo ninguno.

### Resultado en prueba (211 fotos, FP32)

| Métrica | Valor |
|---|---|
| AUC | 0,949 (IC95 % 0,910–0,982) |
| Exactitud | 0,900 |
| Recall de roya | 0,821 (IC95 % 0,723–0,903) |
| Recall de sana | 0,966 |

Intervalos por bootstrap sobre plantas, umbral de 0,41 elegido en validación. **El recall de roya en prueba (0,82) quedó por debajo del 0,90 buscado**: se escapan unas 18 de cada 100 hojas con roya.

### Compresión y exportación

Cuantización estática **INT8** (ONNX Runtime, formato QDQ, calibrada con 100 fotos de entrenamiento). Formatos exportados: `.pth`, `.pt` (TorchScript), `.onnx` FP32 y `.onnx` INT8. La coincidencia PyTorch frente a ONNX FP32 se verificó con `np.allclose` (atol 1e-4): cumple.

| Modelo | Tamaño | Latencia mediana | AUC | Recall de roya |
|---|---|---|---|---|
| PyTorch FP32 (`.pth`) | 42,71 MB | 52,9 ms | 0,949 | 0,821 |
| ONNX FP32 | 42,63 MB | 34,4 ms | 0,949 | 0,821 |
| **ONNX INT8** | **10,77 MB** | **23,1 ms** | 0,951 | 0,842 |

El INT8 es 4,0 veces más pequeño y 2,3 veces más rápido que el modelo PyTorch (en una corrida previa, 2,8 veces). La diferencia de AUC está dentro del ruido: se concluye que **no empeora**, no que mejora. En 6 de 211 fotos la versión comprimida decide distinto (97,2 % de coincidencia). Latencias medidas en la CPU de Colab con un hilo, no en una tablet real.

### Ruta de despliegue

- **Tablet, sin conexión:** modelo INT8 con ONNX Runtime. Funciona sin señal en el lote y la foto no sale del dispositivo.
- **Nube, con conexión:** la GRU (14 días de clima, pronóstico de humedad del día siguiente) se sirve con una API Flask (`/salud` y `/pronostico`). RMSE 2,66 frente a 2,82 de repetir el día anterior. Es opcional: en la Fase 2 el clima no mejoró la alerta.

### Limitaciones

- Recall de roya de 0,82 en prueba; habría que bajar el umbral y volver a medir.
- Una sola semilla, una sola cámara, región y cultivo (café robusta, Ecuador).
- No se generó el formato LiteRT (`.tflite`); se usó ONNX Runtime.
- La API se probó con el cliente de pruebas de Flask, no en un servidor real.
- No es comparable con la Fase 2 (allí eran tres clases y otra arquitectura).

### Contenido del repositorio

- `Centinela_Fase3.ipynb`: notebook ejecutado en Colab, con las salidas visibles.
- `modelos/`: `resnet18_sana_roya.pth`, `resnet18_sana_roya_int8.onnx` y `servicio/` (API del clima).
- `Informe_Tecnico_Centinela_Fase3.pdf` y `Bitacora_IA_Fase3.docx`.

### Datos y atribución

RoCoLe (Parraga-Alava et al., 2019, *Data in Brief*, 25, 104414, CC BY 4.0) y NASA POWER (datos abiertos). El código y el análisis se elaboraron con apoyo de IA (Claude); las decisiones fueron revisadas y asumidas por los autores. Las fotos de RoCoLe no se incluyen en el repositorio.
