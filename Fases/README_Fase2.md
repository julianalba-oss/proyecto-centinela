[⬅️ Volver al README principal](../README.md)

## Fase 2 · CNN, series de tiempo y fusión multimodal

Segunda pieza del proyecto **Centinela del Café**. Se prueba si **sumar el clima reciente a la foto de la hoja** mejora la alerta: una red convolucional lee la imagen, una red recurrente pronostica la humedad con la serie diaria de NASA POWER, y una fusión combina ambas.

**Autores:** Julián Alba, Andrea Olarte, Angie Rojas · Profundización I: Redes Neuronales (EA-N-F-004), Maestría en Ciencia de Datos, Universidad Santo Tomás.

### Resumen

- La red de imágenes (EfficientNet-B0 con ajuste fino) separa hoja sana de enferma con **AUC 0,931** (IC95 % 0,883–0,968), frente a 0,639 del MLP de color de la Fase 1.
- Al **fusionar el clima**, el cambio fue de **+0,000 AUC** (IC95 % −0,003 a +0,003): con estos datos no podemos afirmar que el clima ayude.
- La razón probable: las 1.560 fotos son de solo **5 días**, así que hay apenas 5 ventanas de clima distintas.

### Datos

- **Imágenes (RoCoLe):** 1.560 fotos (sana 791, roya 602, ácaro rojo 167). Partición de la Fase 1, por planta y por grupos de fotos duplicadas: entrenamiento 1.092, validación 232, prueba 236. Redimensionadas a 224 px, normalización de ImageNet y pérdida ponderada por clase.
- **Serie (NASA POWER, Calceta):** 2.192 días (2015-01-01 a 2020-12-31). Objetivo: humedad relativa (RH2M) del día siguiente. Entradas: temperatura, humedad, log(1+lluvia) y seno y coseno del día del año, con ventana de 14 días. Partición cronológica 1.520 / 328 / 330, sin mezclar el futuro.
- **Alineación:** a cada foto se le asocian los 14 días que terminan el día anterior a la toma (evita fuga del futuro). Las fotos son de cinco fechas (9, 10 y 11 de abril, y 1 y 2 de mayo de 2019), y todas las de un mismo día comparten el mismo clima.

### Rama visual: CNN con transferencia de aprendizaje

| Arquitectura | Estrategia | F1 macro (validación) | ms por imagen |
|---|---|---|---|
| ResNet50 | Solo la cabeza | 0,640 | 3,73 |
| ResNet50 | Ajuste fino | 0,678 | 3,74 |
| EfficientNet-B0 | Solo la cabeza | 0,606 | 1,38 |
| **EfficientNet-B0** | **Ajuste fino** | **0,685** | 1,38 |

Se eligió por F1 macro **en validación**, no en prueba. En prueba (236 fotos): F1 macro 0,734 (IC95 % 0,673–0,788), exactitud 0,797 y AUC binario sano/enfermo 0,931. Los intervalos son por bootstrap sobre plantas, no sobre fotos.

**Grad-CAM:** en los aciertos de roya y ácaro rojo el calor se concentra sobre las manchas. En algunas hojas sanas cae sobre la sombra o el suelo, señal de atajo. Los errores más graves (roya clasificada como sana con 90 % a 98 % de confianza) ocurren con lesiones pequeñas o mala luz; la probabilidad del modelo no está calibrada.

### Rama temporal: pronóstico de humedad

| Modelo | RMSE en prueba (puntos de humedad) |
|---|---|
| Repetir el día anterior | 2,82 |
| **ARIMA(2,0,1)** | **2,60** |
| RNN | 2,61 ± 0,01 |
| LSTM | 2,68 ± 0,04 |
| GRU (elegida entre las recurrentes) | 2,64 ± 0,04 |

Media ± desviación sobre 3 semillas. Ninguna red recurrente supera a ARIMA: la humedad de mañana se parece tanto a la de hoy (correlación 0,97 entre días consecutivos) que las líneas base clásicas son difíciles de batir.

**Gradiente que se desvanece, medido:** la señal que llega 20 pasos atrás, tras entrenar, es de unos 4,4·10⁻² en la GRU, 2,0·10⁻² en la LSTM y 1,0·10⁻³ en la RNN simple: las compuertas ayudan, pero no eliminan el problema.

### Fusión multimodal y ablación

Fusión tardía: se concatena el embedding congelado de la CNN con el último estado oculto de la GRU. Cuatro variantes con 5 semillas y las mismas particiones:

| Variante | AUC (IC95 %) |
|---|---|
| Solo imagen | 0,930 (0,881–0,970) |
| Solo serie | 0,483 (0,449–0,517) |
| Fusionado | 0,930 (0,880–0,971) |
| Fusionado con clima permutado (control) | 0,929 (0,879–0,969) |

El control con clima mezclado rinde igual, así que no hay evidencia de aporte climático. Un resultado nulo bien medido sigue siendo un resultado, pero no prueba que el clima sea inútil: con 5 ventanas de clima estos datos no lo pueden medir.

### Limitaciones

- Clima casi constante por foto (5 ventanas para 1.560 fotos).
- Una sola cámara, región y cultivo (café robusta, Ecuador).
- Muestra de prueba pequeña: los intervalos son anchos y no se interpretan diferencias de pocas centésimas.
- La alerta deja pasar alrededor de 16 de cada 100 hojas enfermas (recall 0,842), sobre todo roya incipiente. Es de apoyo a la inspección, no un diagnóstico.
- Etiquetas ruidosas: un par de fotos casi idénticas con etiquetas opuestas, y 134 archivos duplicados que se agruparon para no filtrar entre particiones.

### Datos y atribución

RoCoLe (Parraga-Alava et al., 2019, *Data in Brief*, 25, 104414, CC BY 4.0) y NASA POWER (datos abiertos). Sin datos personales. El código y el análisis se elaboraron con apoyo de IA (Claude); las decisiones fueron revisadas y asumidas por los autores. Las fotos de RoCoLe no se incluyen en el repositorio.
