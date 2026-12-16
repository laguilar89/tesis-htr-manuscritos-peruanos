# Publicar el repositorio en GitHub

1. Descomprimir el archivo ZIP.
2. Abrir la carpeta `tesis_htr_manuscritos_peruanos_hasta_metodologia`.
3. En GitHub, crear un repositorio nuevo, por ejemplo `tesis-htr-manuscritos-peruanos` (sin añadir otro README).
4. Seleccionar **Add file → Upload files** y subir **el contenido de la carpeta** para conservar la estructura.
5. Comprobar que `README.md` se muestre en la portada y que aparezcan las carpetas `docs`, `data`, `figures`, `notebooks`, `src`, `results` y `paperUsados`.

Para subirlo con Git local, desde la carpeta del proyecto:

```bash
git init
git add .
git commit -m "Documentar avance de tesis hasta metodología"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/tesis-htr-manuscritos-peruanos.git
git push -u origin main
```

Reemplazar `TU_USUARIO` por la cuenta real. Antes de hacerlo, revisar que el repositorio no incluya documentos sensibles, imágenes históricas sin autorización, claves ni transcripciones restringidas.

**Más adelante:** cuando el trabajo llegue a implementación, se podrán añadir `src/`, notebooks de entrenamiento y resultados reales. No es necesario hacerlo ahora.
