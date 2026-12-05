---
title: 'Attribute Table Studio el complemento lleva tus tablas de atributos en QGIS al siguiente nivel'
subtitle: "Por José Ruiz Manzanares"
date: 2026-12-05T09:00:00.000Z
summary: "El complemento que permite dar un salto cualitativo en el manejo de tus tablas, hacer análisis estadísticos de todos sus datos, crear tablas dinámicas e incluso realizar comparativos entre dos versiones de fuentes de datos ya sean tablas o geometrías."
draft: false
featured: false
image:
  filename: featured.png
  focal_point: Smart
  preview_only: false
---
El ecosistema de complementos de **QGIS** sigue creciendo con propuestas diseñadas para agilizar nuestro trabajo diario sin necesidad de salir del entorno SIG. Una de las incorporaciones más destacadas de este otoño ha sido **Attribute Table Studio**, publicado a finales de octubre de 2026 por Irene Jaya y compatible tanto con QGIS 3.40 LTR como con QGIS 4.

Este complemento gratuito y de código abierto nace con la idea de transformar la clásica tabla de atributos en un auténtico espacio de análisis exploratorio, integrando en una misma barra tres herramientas clave:

## Attribute Explorer (Manejo de tablas de datos)
• Muestra estadísticas en tiempo real sobre cada columna (valores nulos, histogramas, frecuencias) y filtros avanzados que se recalculan al instante.

![Explorador de atríbutos](light_explorer.png)

Pese a ser la herramienta principal desde ella se puede acceder al resumen estadístico o las herramientas de edición.
![Explorador de atríbutos en edición](light_editing.png)
Los gráficos.
![Gráficos de los datos](light_chart.png)

## Pivot Table (Tablas dinámicas)
• Permite crear tablas dinámicas y resúmenes cruzados directamente desde las capas del proyecto sin tener que exportar los datos a una hoja de cálculo.
![Tabla dinámica](light_pivot.png)

![Gráfico dinámico](light_plot.png)

## Geometry and Table Compare (Comparar Tablas o Geometrías)
• Facilita el control de calidad al comparar dos versiones de una misma capa para detectar elementos añadidos, eliminados o modificados tanto en atributos como en geometría.
![Comparador](light_compare.png)

## Para ampliar detalles
Si quieres conocer a fondo cómo funciona, ver ejemplos prácticos de uso y descubrir todas sus posibilidades para la revisión y depuración de datos, te invitamos a leer el completo análisis que ha preparado nuestro socio y compañero Paulino Vallejo en el blog de Geoinnova:

👉 Leer el análisis completo en el blog de Geoinnova: [Attribute Table Studio: estadísticas, tablas dinámicas y comparación de versiones en la tabla de atributos de QGIS](https://geoinnova.org/blog-territorio/attribute-table-studio-qgis/)

**Enlaces de interés:**

• Ficha oficial en el [repositorio de plugins de QGIS](https://plugins.qgis.org/plugins/attribute-table-studio/#plugin-about)

• Código fuente en [GitHub](https://github.com/irenejaya/attribute-table-studio)

