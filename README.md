# Atlas Social de México · Mapa Interactivo

Mapa web interactivo con datos abiertos de México que permite visualizar y comparar indicadores sociales por entidad federativa, junto con la ubicación de universidades y hospitales.

## Autor

*Aaron Alejandro Bahena Bravo*
Carrera: Ingeniería en Sistemas Computacionales

## Objetivo

Desarrollar un mapa web interactivo de México con Leaflet y datos abiertos en GeoJSON que permita visualizar y comparar la población, la pobreza y la escolaridad por estado (2020 y 2024), junto con la ubicación de universidades y hospitales, para identificar brechas regionales entre el norte, el centro y el sur del país.

## Características

- Mapa coroplético de los 32 estados con una escala de color distinta para cada indicador.
- Selector de indicador: población (millones), pobreza (%) y escolaridad (años).
- Selector de año: 2020 y 2024.
- Capa de universidades y hospitales con agrupamiento (clusters) y marcadores diferenciados.
- Ficha de detalle al seleccionar un estado, con su clave y su cambio respecto a 2020.
- Ranking Top 5 según el indicador y el año elegidos.
- Leyenda dinámica y diseño adaptable a pantallas pequeñas.
##   MAPA PUBLICADO (GITHUB PAGES):https://aaronbahena.github.io/Mapa/

## Estructura del proyecto


├── index.html   # Estructura de la página
├── mapa.css     # Estilos
├── mapa.js      # Lógica del mapa y datos
└── README.md


> Si renombras mapa.html a index.html, el proyecto se puede publicar directamente en GitHub Pages.

## Cómo ejecutarlo

1. Clona el repositorio:
   bash
   git clone https://github.com/<tu-usuario>/<tu-repositorio>.git
   
2. Abre la carpeta del proyecto.
3. Abre index.html en tu navegador (se necesita conexión a internet para cargar Leaflet, el mapa base y el GeoJSON).

## Hallazgos

Existe una brecha regional clara: Chiapas, Guerrero y Oaxaca concentran los mayores niveles de pobreza y la menor escolaridad, mientras que el norte, el Bajío y la Ciudad de México muestran más años de estudio y mayor presencia de universidades y hospitales.
