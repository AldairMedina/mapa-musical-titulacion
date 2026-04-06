# mapa-musical-titulacion

Proyecto de titulación en Matemáticas orientado a construir una cartografía de canciones a partir de sus características acústicas.

## Idea del proyecto

Cada canción se representa como un vector de variables numéricas extraídas del audio.  
A partir de esa representación se construyen:

- una matriz de representación $X \in \mathbb{R}^{N \times d}$,
- un mapa 2D de canciones,
- un grafo de similitud,
- un ranking de canciones puente,
- y rutas entre canciones.

El objetivo no es reconocer géneros “verdaderos” ni modelar gustos de usuarios, sino estudiar **similitud acústica** entre canciones mediante herramientas de álgebra lineal, estadística y teoría de gráficas.

## Pipeline general

Audio -> features acústicos -> matriz $X$ -> estandarización -> PCA -> clusters -> grafo de similitud -> canciones puente -> rutas

## Materiales principales

### Mapas
- `outputs/figures/song_map_all_labels.png`
- `outputs/figures/song_map_numbered.png`

### Grafo
- `outputs/figures/song_graph.png`

### Rutas
- `outputs/figures/selected_route_map.png`
- `outputs/figures/selected_route_graph.png`
- `outputs/tables/selected_route_summary.csv`

### Puentes
- `outputs/tables/top_puentes.csv`

### Matriz de representación
- `outputs/tables/X_matrix_raw.csv`
- `outputs/tables/X_matrix_scaled.csv`
- `outputs/tables/X_feature_inventory.csv`
- `outputs/tables/X_matrix_shape.json`

## Notebook principal

El notebook principal del proyecto es:

`notebooks/notebook_mapa_musical_documentado_v5.ipynb`

Este notebook:
- carga canciones desde Google Drive,
- extrae características acústicas,
- construye la matriz de representación,
- genera mapas,
- construye el grafo de similitud,
- calcula canciones puente,
- y obtiene rutas mínima y humana entre canciones.

## Cómo reproducir

1. Abrir el notebook principal en Google Colab.
2. Montar Google Drive.
3. Colocar las canciones en la carpeta configurada en el notebook.
4. Ejecutar el notebook completo.

## Qué sí hace

- compara canciones por rasgos acústicos resumidos;
- construye una representación matemática del conjunto;
- visualiza cercanía entre canciones;
- detecta canciones con papel conector;
- genera rutas entre canciones en un grafo de similitud.

## Qué no hace

- no reconoce géneros “verdaderos”;
- no usa letras ni contexto cultural;
- no modela gustos de usuarios;
- no intenta replicar Spotify o YouTube Music.

## Autora

Aldair Medina Rodríguez 
Licenciatura en Matemáticas, Facultad de Ciencias, UNAM
