# Capítulo III. Metodología — propuesta

## 3.1. Tipo y diseño

La investigación será **aplicada**, de **enfoque cuantitativo** y con un **diseño experimental computacional comparativo**. Las mismas muestras de prueba serán procesadas por los modelos individuales y por el ensamble.

El método permitirá comparar el rendimiento mediante CER y WER, sin afirmar anticipadamente que la combinación sea superior.

## 3.2–3.3. Variables

| Tipo | Variable | Cómo se observará |
|---|---|---|
| Independiente | Configuración del sistema HTR | CNN–RNN/CTC, TrOCR y ensamble |
| Dependiente | CER | Errores de edición / caracteres de referencia |
| Dependiente | WER | Errores de edición / palabras de referencia |
| Control | Protocolo de evaluación | Mismas líneas de prueba, anotaciones y reglas de medición |
| Descriptiva | Legibilidad, abreviaturas y condición del documento | Se registrará cuando haya información verificable |

## 3.4. Coherencia con la investigación

La matriz de consistencia relaciona **PE1–PE4**, **OE1–OE5**, **HG y HE1–HE3** con la selección del corpus, la comparación de modelos y el análisis de errores.

## 3.5–3.8. Unidad, población y muestra

- **Unidad de análisis prevista:** imagen de una línea manuscrita del siglo XVIII asociada con su transcripción revisada.
- **Población de interés:** manuscritos peruanos de ese periodo que puedan consultarse y transcribirse bajo condiciones autorizadas.
- **Selección:** intencional, según procedencia, fecha, legibilidad y disponibilidad de textos de referencia.
- **Cantidad de documentos, páginas y líneas:** **pendiente de definición** después de revisar el corpus real.
- **División prevista:** entrenamiento, validación y prueba, sin mezclar fragmentos de documentos relacionados. El reparto 70/15/15 es únicamente una referencia preliminar, no una cantidad ya obtenida.

**Dataset Phi:** candidato para evaluación; no está confirmado como corpus definitivo.

## 3.9. Procedimiento propuesto

1. Seleccionar y documentar la procedencia de fuentes y permisos de uso.
2. Revisar la transcripción y extraer imágenes de líneas de las páginas.
3. Separar por documento los conjuntos de entrenamiento, validación y prueba.
4. Adaptar individualmente CNN–RNN/CTC y TrOCR con los datos de entrenamiento.
5. Establecer la alineación y regla de combinación del ensamble utilizando validación.
6. Calcular CER/WER en prueba y revisar casos de error por documento.

**Observación:** con solo dos modelos no existe mayoría cuando discrepan; el desempate deberá establecerse antes de evaluar el conjunto de prueba.

## 3.10. Análisis

Se calcularán CER y WER sobre las mismas transcripciones de prueba y se analizarán errores por documento, especialmente en abreviaturas, grafías históricas y páginas deterioradas. Si el número de documentos lo permite, se considerarán intervalos de incertidumbre por documento.

## Estado actual

Todo lo descrito es **protocolo previsto**. La implementación, los entrenamientos, los valores de CER/WER y las pruebas de hipótesis no se han realizado.
