# 🌊 Simulador de Radiación Solar en el Mar

Simulador interactivo para enseñar cómo la luz solar (UV y PAR) se atenúa con la profundidad en el agua de mar, y cómo calcular dosis de radiación recibida por organismos marinos.

Desarrollado como material didáctico para la **Práctica N°2 de Fisiología de Vegetales Marinos**.

## ¿Qué hace?

- Muestra, con una columna de agua animada, cómo cambia el **color de la luz** con la profundidad (el rojo se atenúa primero; el azul y el verde penetran más).
- Calcula en vivo la **dosis energética** y la **dosis biológicamente efectiva (BED)** — usando los espectros de acción de Setlow (daño al ADN) y Jones & Kok (inhibición de la fotosíntesis) — según profundidad, tipo de agua y tiempo de exposición.
- Incluye datos reales de irradiancia de la práctica, listos para explorar sin necesidad de cargar nada.
- Permite **cargar datos propios** (Excel o CSV) de irradiancia y de espectros de acción, para usarlo con mediciones de otras prácticas, campañas de terreno o cursos.

## Cómo usarlo

No requiere instalación. Dos formas:

1. **Online:** abrí el link de GitHub Pages de este repositorio (ver sección "About" o Settings → Pages).
2. **Local:** descargá `index.html` y abrilo con doble clic en cualquier navegador (Chrome, Edge, Firefox).

Todo el cálculo ocurre en el navegador de cada usuario — no se envían ni almacenan datos en ningún servidor.

## Formato de datos propios

- **Irradiancia:** columna 1 = longitud de onda (nm), columna 2 = irradiancia (W m⁻²). Un archivo por espectro.
- **Espectros de acción:** columna 1 = longitud de onda (nm), columnas siguientes = respuesta biológica relativa (una columna por espectro).

## Autoría

**Dr. Nelso Navarro Martínez**
Laboratorio de Ecofisiología y Biotecnología de Algas (LEBA)
Facultad de Ciencias, Universidad de Magallanes

Material de uso educativo. No modificar ni redistribuir sin autorización del autor.

## Referencias

- Setlow, R. B. (1974). The wavelengths in sunlight effective in producing skin cancer.
- Jones, L. W., & Kok, B. (1966). Photoinhibition of chloroplast reactions.
- Kirk, J. T. O. (1994). *Light and Photosynthesis in Aquatic Ecosystems*.
- Jerlov, N. G. (1976). *Marine Optics*.
