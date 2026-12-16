# Capítulo I. Introducción — resumen del planteamiento

## Situación problemática

Los manuscritos peruanos del siglo XVIII presentan formas de escritura, abreviaturas y condiciones físicas que dificultan la transcripción automática. La disponibilidad de imágenes digitalizadas no equivale a disponer de sus textos para búsqueda o análisis.

## Problema general (PG)

¿Qué diferencias de desempeño, medidas mediante CER y WER, existen entre un ensamble de modelos HTR y los modelos individuales que lo integran al transcribir manuscritos peruanos del siglo XVIII?

## Problemas específicos

- **PE1.** ¿Qué criterios de selección, preparación y transcripción permiten construir un corpus adecuado para evaluar modelos HTR con manuscritos peruanos del siglo XVIII?
- **PE2.** ¿Qué diferencias de desempeño presentan los modelos HTR individuales seleccionados cuando se evalúan con los mismos documentos mediante CER y WER?
- **PE3.** ¿Qué diferencias de CER y WER presenta el ensamble frente al modelo individual con mejor resultado en el mismo conjunto de prueba?
- **PE4.** ¿Qué tipos de errores se presentan con mayor frecuencia y cómo cambia el desempeño del ensamble según la calidad de las imágenes y las características de la escritura?

## Objetivo general (OG)

Desarrollar y evaluar un ensamble de modelos de reconocimiento de escritura manuscrita (HTR) para transcribir documentos peruanos del siglo XVIII, y comparar su desempeño con el de modelos individuales mediante las métricas CER y WER.

## Objetivos específicos

- **OE1.** Seleccionar, organizar y revisar un corpus de imágenes de manuscritos peruanos del siglo XVIII con sus transcripciones de referencia, definiendo criterios de inclusión y particiones de datos independientes.
- **OE2.** Preparar y segmentar las imágenes de escritura, aplicando reglas uniformes para una evaluación comparable.
- **OE3.** Adaptar y evaluar al menos dos modelos HTR individuales de arquitecturas diferentes con un protocolo común.
- **OE4.** Diseñar e implementar un ensamble de predicciones y compararlo con el mejor modelo individual mediante CER y WER.
- **OE5.** Analizar errores y desempeño según características de la escritura y el estado de las imágenes.

## Hipótesis general (HG)

El ensamble de modelos HTR adaptados a manuscritos peruanos del siglo XVIII obtiene menores tasas de error de caracteres (CER) y de palabras (WER) que el mejor modelo individual evaluado con el mismo conjunto de prueba.

## Hipótesis específicas

- **HE1.** Los reconocedores de distintas arquitecturas presentan diferencias de desempeño, medidas mediante CER y WER, sobre el mismo corpus.
- **HE2.** La combinación de predicciones mediante alineación y votación reduce CER y WER frente al modelo individual de menor error.
- **HE3.** La diferencia de desempeño varía con la legibilidad de las imágenes, las abreviaturas y las características de la escritura.

**Estado:** enunciados de la propuesta. No se consideran demostrados.
