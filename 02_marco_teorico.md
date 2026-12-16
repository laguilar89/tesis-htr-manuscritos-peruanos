# Capítulo II. Marco teórico — resumen

## 2.1. Antecedentes de investigación

Los antecedentes nacionales incluyen investigaciones sobre HTR de manuscritos históricos peruanos, como los trabajos de **Choque Dextre (2024)** y **Tarazona Cruz (2024)**. En el ámbito internacional se revisan trabajos sobre modelos de reconocimiento histórico, Transformers y sistemas de combinación de reconocedores.

Los resultados de distintos autores no pueden compararse directamente sin tener en cuenta época, idioma, unidad de reconocimiento (palabras, líneas o páginas), corpus y procedimiento de evaluación.

## 2.2. Bases teóricas

- **HTR:** reconocimiento automático de escritura manuscrita a partir de imágenes.
- **CNN–RNN/CTC:** las redes convolucionales extraen características visuales, las recurrentes procesan secuencias y CTC permite relacionar la secuencia de entrada con el texto sin segmentar cada carácter.
- **TrOCR:** arquitectura de codificador y decodificador basada en Transformers, adaptable mediante ajuste fino (*fine-tuning*).
- **Ensamble de modelos:** combinación de predicciones de reconocedores individuales. En secuencias de texto se necesita alinear caracteres o palabras antes de combinarlos.
- **Ground truth:** transcripción revisada que sirve como referencia para entrenamiento o medición.
- **CER y WER:** métricas de error por caracteres y palabras, calculadas con sustituciones, inserciones y eliminaciones; valores menores indican menos errores.

## 2.3. Marco conceptual

Los términos centrales son: manuscrito histórico, corpus, transcripción diplomática, segmentación de líneas, aprendizaje profundo, TrOCR, CNN–RNN/CTC, transferencia de aprendizaje, ensamble, conjunto de prueba y fuga de datos.

**Delimitación:** este documento reúne antecedentes y conceptos, no describe implementaciones ya realizadas ni resultados del proyecto. La propuesta experimental pertenece al capítulo III.

Véase [referencias.md](referencias.md) para fuentes bibliográficas.
