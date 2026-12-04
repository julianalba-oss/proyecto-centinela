# ☕ Proyecto Centinela: Sistema de Alerta Temprana en Caficultura

**Desarrollo Integral — Fases 1, 2 y 3 (De la Línea Base al Despliegue en Campo)**  
*Maestría en Ciencia de Datos | Asignaturas: Deep Learning y Profundización I: Redes Neuronales*  
*Universidad Santo Tomás*

---

## 👥 Equipo de Trabajo
* **Andrés Julián Alba Gualteros**
* **Angie Camila Rojas**
* **Andrea Olarte Trujillo**

📅 **Fecha:** Diciembre de 2026  
📌 **Estado:** Fases 1, 2 y 3 Completadas ✅

---

## 🎯 1. Problema y Cliente
**Centinela** es un sistema de alerta temprana diseñado para detectar hojas de café afectadas por **roya del cafeto** (*Hemileia vastatrix*) y **ácaro rojo** (*Oligonychus yothersi*).

* **Cliente objetivo:** Pequeños caficultores en zonas rurales sin conectividad constante.
* **Propuesta de valor e impacto:** La detección oportuna permite al agricultor decidir si debe inspeccionar a fondo su lote o aplicar tratamientos focalizados. En su versión industrializada (Fase 3), el diagnóstico visual corre **sin conexión directamente en una tablet de campo**, preservando la privacidad de los datos y evitando fumigaciones preventivas a ciegas.

---

## 🧭 2. Evolución del Proyecto y Documentación por Fases

El sistema evolucionó desde un modelo tabular de referencia hasta un modelo visual comprimido listo para despliegue *edge* (en dispositivo), complementado por una API opcional de pronóstico climático:


| Módulo | Enfoque Técnico | Resultado Principal | Documentación Detallada |
| :--- | :--- | :--- | :--- |
| **Fase 1** | Línea base tabular (**MLP** sobre 12 variables RGB/HSV) y auditoría de fuga de datos. | **AUC: 0.639** (tras depurar 67 pares de duplicados). | [📘 Ver detalle Fase 1](./Fases/README_Fase1.md) |
| **Fase 2** | Visión por computador (**CNN**), series climáticas (**RNN/LSTM/GRU**) y **fusión multimodal**. | **AUC: 0.93** en imagen (`EfficientNet-B0`); el clima no aporta ganancia (`Δ AUC +0.000`). | [📗 Ver detalle Fase 2](./Fases/README_Fase2.md) |
| **Fase 3** | Optimización de *pipelines*, entrenamiento **ResNet-18**, cuantización **ONNX INT8** y despliegue *offline* + API Flask. | **AUC: 0.949** (`FP32`) / **0.951** (`INT8`, **10.77 MB**, **24.2 ms** de latencia en CPU). | [📙 Ver detalle Fase 3](./Fases/README_Fase3.md) |


### 💡 Lecciones Metodológicas Clave
1. **Una métrica alta no es evidencia sin auditar los datos:** La revisión humana detectó fotos duplicadas ocultas entre entrenamiento y prueba.
2. **Las líneas base protegen contra la complejidad innecesaria:** Comparar contra ARIMA y Persistencia evitó sobrevalorar redes recurrentes donde la autocorrelación diaria domina.
3. **Un resultado negativo bien medido es un hallazgo válido:** El clima no mejoró la alerta en Fase 2 porque las fotos se capturaron en apenas 5 días; por ello, en Fase 3 se desacopló hacia una API opcional en la nube.
4. **Eficiencia sin pérdida de precisión en *edge*:** La cuantización estática **INT8** redujo el peso del modelo **4.0×** y aceleró la inferencia **2.8×** sin degradar el AUC.
5. **Supervisión crítica sobre herramientas de IA:** Todo el código y análisis asistido por IA fue auditado, validado y asumido por los autores.

---

## 📊 3. Fuente de Datos y Originalidad

* **Dataset base:** Parraga-Alava, J., Cusme, K., Loor, A. y Santander, E. (2019). *RoCoLe: A robusta coffee leaf images dataset* (Versión 2). Mendeley Data (`Data in Brief`, 25, 104414). [https://doi.org](https://doi.org)
* **Licencia y trazabilidad:** CC BY 4.0 (las fotografías crudas no se redistribuyen en el repositorio). Se documentaron el DOI, fechas de descarga, particiones deterministas (`semilla 42`) y huellas criptográficas **SHA-256**.
* **Volumen y cobertura:** 1.560 fotografías de 390 plantas de café robusta en Calceta, Manabí (Ecuador) —de las cuales **1.393 imágenes** (791 sanas y 602 con roya) se emplean en el flujo binario de la Fase 3—, complementadas con series meteorológicas diarias de *NASA POWER*.

---

## 📂 4. Entregables y Estructura del Repositorio

| Recurso | Descripción | Acceso |
| :--- | :--- | :--- |
| **Propuesta Técnica (PDF)** | Documento formal con el planteamiento, alcance y metodología de la Fase 1. | [📄 Ver PDF](./documentos/Propuesta_de_Datos_Centinela_Fase1.pdf) |
| **Dataset Procesado (CSV)** | Matriz tabular con las 12 características de color calculadas y etiquetas binarias. | [📊 Descargar CSV](./documentos/dataset_centinela.csv) |
| **Paquete Completo Fase 1 (ZIP)** | Datos tabulares, partición depurada (`particion_semilla42_v2.csv`), informe técnico-ético y bitácora de IA. | [📦 Descargar Fase 1](./documentos/Centinela_Fase1.zip) |
| **Paquete Completo Fase 2 (ZIP)** | Experimentos CNN, series climáticas, fusión multimodal y reportes. | [☁️ Descargar Fase 2 (OneDrive)](./documentos/Centinela_Fase2.zip) |
| **Fase 2 — Carpeta Figuras** | Gráficas de entrenamiento, curvas ROC/PR, matrices de confusión y mapas de calor Grad-CAM. | [🖼️ Descargar Figuras (OneDrive)](https://usantotomaseduco-my.sharepoint.com/:u:/g/personal/prof_espsig_usta_edu_co/IQC1X_3fxW50T7PEOGaOaih9Adz0eJOPqRfZoDFiLYo1VSM?e=dTPAZ5) |
| **Fase 2 — Carpeta Pesos** | Modelos entrenados y *checkpoints* serializados (CNN, GRU y arquitectura de fusión multimodal). | [⚖️ Descargar Pesos (OneDrive)](https://usantotomaseduco-my.sharepoint.com/:u:/g/personal/prof_espsig_usta_edu_co/IQBRQs2OQs6vQI9haO1ApnUiAbAXiTYG8UJEK6UCtNkgiIE?e=s7YElc) |
| **Fase 3 — Notebook y Artefactos** | `Centinela_Fase3.ipynb`, modelos (`resnet18_sana_roya.pth`, `resnet18_sana_roya_int8.onnx`), API Flask (`servicio/`), informe y bitácora. | [🚀 Descargar Fase 3]([./Fases/README_Fase3.md](https://usantotomaseduco-my.sharepoint.com/:u:/g/personal/prof_espsig_usta_edu_co/IQDmevHe1UICRYIHu4RpZWuhAcp0wiNJn_0KLeLtBLkae3w?e=dnojIe) |

```text
Proyecto-centinela/
├── Fases/
│   ├── README_Fase1.md
│   ├── README_Fase2.md
│   └── README_Fase3.md
├── documentos/
│   ├── Propuesta_de_Datos_Centinela_Fase1.pdf
│   ├── dataset_centinela.csv
│   └── Centinela_Fase1.zip
├── modelos/
│   ├── resnet18_sana_roya.pth
│   ├── resnet18_sana_roya_int8.onnx
│   └── servicio/
├── Centinela_Fase3.ipynb
├── Informe_Tecnico_Centinela_Fase3.pdf
├── Bitacora_IA_Fase3.docx
└── README.md
```

```

---

## ⚖️ 5. Riesgos Éticos, Limitaciones y Mitigación

* **Falsos Negativos (Riesgo crítico):** En Fase 2 (`EfficientNet-B0`, 3 clases) se escaparon ~16 de cada 100 hojas enfermas; en Fase 3 (`ResNet-18` binaria, umbral `0.41`), el *Recall* de roya en prueba fue **0.821** (~18 de cada 100 hojas con roya no detectadas), por debajo de la meta operativa de `0.90`. Se recomienda recalibrar el umbral de decisión antes de llevarlo a campo.
* **Atención espuria e interpretabilidad:** Los mapas **Grad-CAM** (Fase 2) evidenciaron atención ocasional al fondo de la hoja, motivando futuras mejoras en recorte o segmentación previa.
* **Sesgo de cobertura y validez experimental:** Entrenado sobre café *Robusta* de una sola región y cámara (Ecuador), con una sola semilla de entrenamiento en Fase 3 y latencias medidas en CPU de Colab (no en hardware físico de tablet). Además, las métricas de Fase 3 (binaria: sana vs. roya) no son directamente comparables con Fase 2 (3 clases).
* **Privacidad y gobernanza:** En el despliegue *offline* en tablet, las fotografías nunca abandonan el dispositivo del agricultor. Alineado con el *Marco Ético para la Inteligencia Artificial en Colombia* (Guío Español et al., 2021), **Centinela** opera estrictamente bajo supervisión humana (*Human-in-the-Loop*).
