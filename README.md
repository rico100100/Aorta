# Aorta · Biblioteca de cirugía vascular

Aorta reúne guías clínicas, herramientas de cálculo, material de consulta y cuestionarios interactivos en español. La portada permite buscar por tema o recorrer el catálogo por categorías.

**[Abrir la biblioteca en GitHub Pages](https://rico100100.github.io/Aorta/)**

## Qué encontrarás

| Sección | Recursos |
| --- | --- |
| [Guías clínicas](https://rico100100.github.io/Aorta/#guias) | Guías y resúmenes de la ESVS sobre patología aórtica, trauma vascular e infección protésica. Incluye la [guía ESVS 2026 sobre infección protésica vascular](https://rico100100.github.io/Aorta/2026-esvs-infeccion-protesica/). |
| [Calculadoras](https://rico100100.github.io/Aorta/#calculadoras) | Herramientas de riesgo cardiovascular perioperatorio, VQI-CRI y fragilidad. |
| [Técnicas y dispositivos](https://rico100100.github.io/Aorta/#tecnicas) | REBOA y ECMO, cierre vascular con ProGlide, requisitos anatómicos de endoprótesis y explantación abierta. |
| [Temas de consulta](https://rico100100.github.io/Aorta/#consulta) | Tablas y guías sobre infecciones protésicas, vasculitis, tejido conectivo, farmacología y otros temas vasculares. |
| [Cuestionarios](https://rico100100.github.io/Aorta/#estudio) | [TestAPP](https://rico100100.github.io/Aorta/testapp/) para practicar con historial y repaso de fallos, y [Preguntas 1](https://rico100100.github.io/Aorta/preguntas1/) como opción adicional. |

El [manual de TestAPP](testapp/README.md) explica cómo cargar preguntas, configurar sesiones y revisar los resultados.

## Estructura y publicación

- [`index.html`](index.html) contiene el catálogo y su buscador.
- Cada recurso tiene una carpeta con su propio `index.html` y los archivos que necesita.
- [`assets/aorta.css`](assets/aorta.css) contiene los estilos compartidos.

GitHub Pages publica el sitio desde la raíz de la rama `main`. Para incorporar un recurso, añade su carpeta y enlaza su `index.html` desde la categoría correspondiente de la portada.
