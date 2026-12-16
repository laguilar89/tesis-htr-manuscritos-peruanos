# Dataset — etapa de planificación

**No se han incluido imágenes ni transcripciones reales.** El conjunto de datos que se utilizará en la tesis todavía está en evaluación.

Se prevé trabajar con **imágenes de líneas manuscritas** del Perú, siglo XVIII, acompañadas de sus transcripciones verificadas. Cada registro deberá poder relacionarse con una página y un documento.

La [plantilla_registro.csv](plantilla_registro.csv) está vacía a propósito. Sus columnas propuestas son:

| Columna | Propósito |
|---|---|
| `linea_id` | Identificador único de la línea |
| `documento_id` | Documento de origen |
| `pagina_id` | Página de procedencia |
| `anio` | Fecha sustentada |
| `fuente` | Archivo o institución |
| `ruta_imagen` | Ubicación autorizada de la imagen |
| `transcripcion` | Texto de referencia verificado |
| `particion` | Entrenamiento, validación o prueba (aún no asignada) |
| `permiso_uso` | Condición de uso documentada |

**Importante:** no completar la plantilla con datos ficticios; no subir al repositorio público imágenes ni transcripciones con derechos no aclarados.
