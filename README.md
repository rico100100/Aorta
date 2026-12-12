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

## Estructura del repositorio

- [`index.html`](index.html) contiene el catálogo, los enlaces y la navegación por categorías. Se puede recorrer con JavaScript desactivado.
- [`assets/aorta.css`](assets/aorta.css) define la paleta, la tipografía, las tablas y la navegación de retorno. [`assets/catalogo.css`](assets/catalogo.css) y [`assets/catalogo.js`](assets/catalogo.js) dan estilo a las tarjetas y habilitan la búsqueda.
- Los módulos conservan sus rutas HTML y sus archivos asociados. El catálogo incluye también las páginas HTML con nombres distintos de `index.html`.

## Prueba local

Desde la raíz del repositorio, ejecuta:

```bash
python3 -m http.server 8000
```

Abre [la portada local](http://localhost:8000/) y comprueba el catálogo con el modo adaptable del navegador a 390 y 1280 px. Abre cada módulo desde su tarjeta, prueba **Volver al catálogo** y revisa sus controles. Prueba también el buscador con y sin tildes y desactiva JavaScript para comprobar que las categorías y los enlaces siguen disponibles.

## Añadir un módulo

1. Guarda el HTML y sus recursos en una carpeta del repositorio. Usa rutas relativas para imágenes, scripts y hojas de estilos.
2. Enlaza `assets/aorta.css` y añade el enlace **Volver al catálogo** con rutas relativas al HTML. Por ejemplo, en una carpeta de primer nivel:

   ```html
   <!-- En head -->
   <link rel="stylesheet" href="../assets/aorta.css">
   <!-- En body -->
   <div class="aorta-module-bar">
     <a href="../index.html"><span aria-hidden="true">←</span> Volver al catálogo</a>
   </div>
   ```

3. Añade una tarjeta en la sección correspondiente de [`index.html`](index.html). Enlaza al archivo HTML concreto. Si creas una categoría, actualiza también la navegación.
4. Prueba el módulo y sus enlaces en ambos anchos. GitHub Pages publica el sitio desde la raíz de la rama `main`.
