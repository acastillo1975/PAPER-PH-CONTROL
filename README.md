# Proyecto LaTeX: Optimización del pH de Jugo Encalado

Este directorio contiene el código fuente y los recursos para la tesis doctoral sobre control de pH en la industria azucarera.

## Estructura del Proyecto

- **src/**: Contiene los archivos fuente `.tex` del documento.
  - `main.tex`: Archivo principal para compilar.
  - `00_configuracion.tex`: Paquetes y configuración global.
  - `01_titulo.tex` a `06_anexos.tex`: Secciones del documento.
- **figuras/**: Imágenes y gráficos organizados por categoría.
  - `datos/`: Gráficos de procesamiento de datos.
  - `modelos/`: Resultados de modelos ML (DNN, RF, SVR, etc.).
  - `resultados/`: Imágenes generales de resultados.
  - `diagramas/`: Diagramas metodológicos y de proceso.
  - `otros/`: Logos y anexos.
- **bibliografia/**: Archivos `.bib` de referencias bibliográficas.
- **output/**: Directorio para los PDFs finales generados.
  - `versiones_anteriores/`: Histórico de versiones previas.
- **build/**: Directorio recomendado para archivos temporales de compilación.

## Instrucciones de Compilación

Para compilar el documento, se recomienda usar `latexmk` o configurar su editor para usar `pdflatex` + `biber`.

### Desde línea de comandos (ejemplo):

```bash
cd src
pdflatex -output-directory=../build main.tex
biber --input-directory=../build --output-directory=../build main
pdflatex -output-directory=../build main.tex
```

Nota: La configuración de `graphicspath` en `00_configuracion.tex` permite que LaTeX encuentre las imágenes en `../figuras/` automáticamente.

## Requisitos

- Distribución LaTeX (TeX Live, MiKTeX, etc.)
- Paquetes requeridos: `biblatex` (backend=biber), `graphicx`, `tabularray`, `siunitx`, etc. (ver `src/00_configuracion.tex`).
