# Reconocimiento automático de documentos manuscritos peruanos del siglo XVIII mediante un ensamble de modelos HTR

**Proyecto de tesis · Maestría en Ingeniería de Sistemas e Informática, mención en Inteligencia Artificial · UNMSM · 2026**  
**Autor:** Luis Enrique Aguilar Campos

> **Estado real del proyecto: avance hasta el Capítulo III (Metodología).** Los capítulos I, II y III están redactados como propuesta de investigación. Todavía no se ha seleccionado el corpus definitivo, no se han entrenado modelos HTR ni se han obtenido resultados experimentales.

## Descripción

La investigación propone desarrollar y evaluar un **ensamble de reconocedores de escritura manuscrita (HTR)** para manuscritos peruanos del siglo XVIII. Las variaciones de escritura, las abreviaturas históricas y el deterioro de los documentos dificultan su transcripción automática.

Se estudiarán inicialmente dos arquitecturas diferentes, **CNN–RNN/CTC** y **TrOCR**, y se propondrá combinar sus predicciones mediante alineación y una regla de selección o votación. La hipótesis central es que el ensamble podría reducir los errores de caracteres (**CER**) y de palabras (**WER**) frente al mejor modelo individual. Esta mejora **aún no ha sido comprobada**.

## Avance de la tesis

| Capítulo | Contenido | Estado |
|---|---|---|
| I. Introducción | Problema, justificación, objetivos e hipótesis | Redactado |
| II. Marco teórico | Antecedentes, bases teóricas y marco conceptual | Redactado |
| III. Metodología | Diseño experimental, variables, muestra prevista y evaluación | Redactado como propuesta |
| IV en adelante | Implementación, entrenamiento, resultados y discusión | **Pendientes** |

## Pregunta general

¿Qué diferencias de desempeño, medidas mediante CER y WER, existen entre un ensamble de modelos HTR y los modelos individuales que lo integran al transcribir manuscritos peruanos del siglo XVIII?

## Objetivo general

Desarrollar y evaluar un ensamble de modelos de reconocimiento de escritura manuscrita (HTR) para transcribir documentos peruanos del siglo XVIII, y comparar su desempeño con el de modelos individuales mediante CER y WER.

## Objetivos específicos

- **OE1:** Seleccionar y revisar un corpus de imágenes y transcripciones de referencia.
- **OE2:** Preparar y segmentar las imágenes bajo reglas uniformes.
- **OE3:** Adaptar y evaluar dos modelos HTR de arquitecturas distintas.
- **OE4:** Diseñar un ensamble y compararlo con el mejor modelo individual.
- **OE5:** Analizar errores según el tipo de escritura y el estado de los manuscritos.

Las hipótesis general y específicas figuran en [docs/01_planteamiento.md](docs/01_planteamiento.md).

## Propuesta metodológica

![Esquema conceptual del proyecto](figures/esquema_metodologico.svg)

1. Identificar documentos peruanos del siglo XVIII, con imágenes y transcripciones verificables.
2. Preparar imágenes de **líneas manuscritas** asociadas con su texto de referencia (*ground truth*).
3. Separar entrenamiento, validación y prueba **por documento**, para evitar fuga de datos.
4. Ajustar por separado CNN–RNN/CTC y TrOCR.
5. Definir un mecanismo de alineación y combinación usando **solo validación**.
6. Comparar CER y WER de los modelos individuales y el ensamble en la misma prueba.

> **Esta lista describe lo planificado en la metodología; no son actividades experimentales ya ejecutadas.** El corpus (incluido Dataset Phi) permanece en evaluación; las proporciones y la cantidad real de líneas no están cerradas.

## Estructura del repositorio

```text
tesis_htr_manuscritos_peruanos_hasta_metodologia/
├── README.md
├── docs/
│   ├── 01_planteamiento.md
│   ├── 02_marco_teorico.md
│   ├── 03_metodologia.md
│   ├── referencias.md
│   └── guia_publicacion_github.md
├── data/
│   ├── README.md
│   └── plantilla_registro.csv
├── figures/
│   └── esquema_metodologico.svg
├── notebooks/
│   ├── README.md
│   └── 01_inventario_dataset.ipynb
├── src/
│   └── README.md
├── results/
│   └── README.md
├── paperUsados/
│   └── README.md
├── .gitignore
└── LICENCIA_PENDIENTE.md
```

**Avance técnico deliberadamente limitado:** se añade únicamente una plantilla CSV y un notebook de inventario inicial, que no contienen datos reales. Los programas de entrenamiento, ensamble y evaluación se incorporarán cuando esas etapas formen parte del trabajo realizado.

## Documentación

- [Planteamiento, objetivos e hipótesis](docs/01_planteamiento.md)
- [Antecedentes y bases teóricas](docs/02_marco_teorico.md)
- [Metodología del estudio](docs/03_metodologia.md)
- [Referencias académicas](docs/referencias.md)
- [Cómo publicar en GitHub](docs/guia_publicacion_github.md)

## Uso de datos y créditos

No se incluyen imágenes, transcripciones ni pesos de modelos de terceros. Cualquier reutilización del material histórico deberá respetar los permisos de la institución que lo custodia. La licencia del contenido propio del repositorio todavía debe decidirse.
