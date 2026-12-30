# Cálculo I para Ingeniería · R Markdown

Sitio de estudio basado en el programa oficial de Cálculo 1 (UAO, código 131235). Incluye páginas de nivelación, índices de módulo, páginas independientes por sesión y talleres con pistas y soluciones plegables.

## Generar el sitio

Requisitos: R y paquete `rmarkdown`. Desde la carpeta del proyecto ejecuta:

```r
install.packages("rmarkdown")
rmarkdown::render_site()
```

Abre `docs/index.html`. La configuración `_site.yml` define el menú superior, tonos azules e índice de contenidos flotante. Las fórmulas usan MathJax. GitHub Pages puede publicarse desde la carpeta `/docs`.

## Organización

- `pre_*.Rmd`: prerrequisitos y diagnóstico.
- `modulo1.Rmd` a `modulo4.Rmd`: índices de límites, derivada, integral y series.
- `m*_s*.Rmd`: una página por sesión.
- `taller_*.Rmd`: práctica guiada, pistas y respuestas.
- `styles.css`: estilo visual azul y minimalista.

El ZIP recibido contenía libros completos y documentos de apoyo. Este sitio utiliza el programa y talleres del curso como guía; no vuelve a distribuir los libros comerciales incluidos.


## Banco de ejercicios ampliado

Se añadieron 170 ejercicios originales: 30 de diagnóstico y nivelación, 30 de límites, 40 de derivadas, 50 de integrales y 20 de sucesiones y series. Las 12 preguntas previas de diagnóstico y nivelación se conservaron como repaso: en total son 182 ejercicios de práctica, además de los cuatro talleres originales.

- Las respuestas y las pistas se muestran solo al abrir el control desplegable correspondiente.
- La práctica se organiza por nivel básico, intermedio y reto, y los módulos ofrecen enlaces directos a cada sesión.
- Las fórmulas principales se presentan en líneas independientes, centradas y con separación vertical. Los ejemplos guiados conservan las explicaciones visibles.
- Se corrigió el factor algebraico del ejemplo de límite trigonométrico en la sesión y en el taller correspondiente; el resultado de 9/4 permanece igual.
