[⬅️ Volver al README principal](../README.md)

## Fase 1 · Línea base con un MLP

Primera pieza del proyecto **Centinela del Café**: una alerta temprana de hojas de café enfermas (roya o ácaro rojo) frente a hojas sanas. Esta fase fija una **línea base honesta** con la información más sencilla posible: 12 números de color por foto y un perceptrón multicapa (MLP) en PyTorch.

**Autores:** Julián Alba, Andrea Olarte, Angie Rojas · Deep Learning (EA-N-F-004), Maestría en Ciencia de Datos, Universidad Santo Tomás.

### Datos

- **RoCoLe** (Parraga-Alava et al., 2019, CC BY 4.0): 1.560 fotos de hojas de café robusta de 390 plantas (4 fotos por planta). No es un conjunto de Kaggle.
- Clases casi equilibradas: 791 sanas (50,7 %) y 769 enfermas (49,3 %), con lo que no hizo falta corregir el desbalance.
- Cada foto se resume en 12 números de color (promedio y variación de rojo, verde y azul, y de tono, saturación y brillo).
- **Partición por planta:** 273 plantas para entrenar, 58 para validar y 59 para la prueba final (236 fotos). Una verificación automática comprueba que ninguna planta está en dos grupos.

### Hallazgo de calidad de datos: fotos duplicadas

Las huellas SHA-256 mostraron **67 pares de fotos idénticas** guardadas bajo plantas distintas (134 archivos). Una partición solo por planta dejaba 37 de esos pares repartidos entre entrenamiento y evaluación. Se corrigió manteniendo juntas las plantas que comparten copias (352 grupos de plantas): el AUC en prueba pasó de **0,686 a 0,639**, y por eso las cifras de esta fase son las corregidas.

Además, una foto (`C11P11HE.jpg`) tiene el nombre mal escrito en el conjunto original; el primer script la omitió (1.559 en lugar de 1.560) y se corrigió cruzando con el archivo de clases.

### Modelo

MLP de 12 entradas, dos capas ocultas con ReLU y una salida (logit); pérdida `BCEWithLogitsLoss`, optimizador Adam (tasa 0,001), bucle de entrenamiento explícito y semilla 42.

**Sobreajuste provocado a propósito:** con una red grande (256 y 128 neuronas) y 150 épocas, la pérdida de validación toca su mínimo en la época 7 (0,64) y luego sube a 1,13 mientras la de entrenamiento baja a 0,20. Se corrigió con Dropout y con detención temprana. El modelo final (red grande, mejor época, sin mirar la prueba) tiene pérdida de validación de 0,641 frente a 0,644 con Dropout.

### Resultado en prueba (236 fotos, 59 plantas)

| Métrica | Valor |
|---|---|
| AUC | 0,639 (IC95 % 0,571–0,709) |
| Exactitud | 58,9 % |
| Recall de enfermas | 60,0 % (precisión 59,5 %) |
| Recall de sanas | 57,8 % (precisión 58,3 %) |
| Regresión logística (referencia) | AUC 0,634 |

Una regresión logística, mucho más simple, rinde igual: la limitación está en los datos de color, no en el modelo. Las hojas sanas y enfermas tienen colores promedio muy parecidos (la mayor diferencia es de 0,23 desviaciones estándar).

| Por cada 100 hojas… | Umbral 0,5 | Umbral de alerta 0,42 |
|---|---|---|
| enfermas no detectadas | 40 | 17 |
| sanas con alarma sin causa | 42 | 56 |

El umbral 0,42 se eligió en validación para detectar al menos 80 % de las enfermas. Lo que más se escapa es la roya en nivel 1 (manchas pequeñas): con umbral 0,5 solo se detecta el 55 %.

### Ética y decisión

Se aplicó el *Marco ético para la inteligencia artificial en Colombia* (Guío Español et al., 2021): transparencia (se reportan los errores por cada 100 hojas), control humano, responsabilidad y beneficio social. Dejar pasar la enfermedad es el error más caro, pero bajar el umbral dispara las falsas alarmas. **Decisión:** el modelo solo sirve para priorizar qué plantas inspeccionar a simple vista; **no debe usarse para decidir aplicaciones de fungicida.**

### Limitaciones

- Un solo cultivo (café robusta, Ecuador) y una sola cámara.
- Prueba de solo 59 plantas, con margen de error amplio.
- Con un acierto cercano al 59 %, el color promedio no basta: la Fase 2 pasa a leer la foto completa con una red convolucional.

### Datos y atribución

RoCoLe (Parraga-Alava et al., 2019, *Data in Brief*, 25, 104414, CC BY 4.0). El código y el análisis se elaboraron con apoyo de IA (Claude); cada interacción relevante está en la bitácora y las decisiones fueron revisadas y asumidas por los autores. Las fotos de RoCoLe no se incluyen en el repositorio.
