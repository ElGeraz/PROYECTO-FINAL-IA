# Ruta turística en Aguascalientes

Proyecto final de Fundamentos de Inteligencia Artificial. Encuentra el orden de visita que minimiza la distancia entre 10 lugares de Aguascalientes.

## Contenido
- `ruta_turistica.ipynb`: notebook con todo el flujo (datos, métodos, pruebas, gráficas y conclusiones).
- `data/lugares.csv`: 10 lugares con coordenadas tomadas a mano de Google Maps 
- `figures/`: gráficas generadas por el notebook.

## Cómo ejecutar
1. `pip install -r requirements.txt`
2. Abrir `ruta_turistica.ipynb` en VS Code (con la extensión Jupyter) o subirlo a Google Colab junto con la carpeta `data`.
3. Ejecutar todas las celdas (Run All). La semilla es fija (42), así que los resultados son reproducibles.

## Demostración
La última sección del notebook (Paso 8) es la demostración: se escribe el lugar donde empieza el turista en la variable `MI_INICIO` y el programa devuelve el orden de visita, la distancia, el tiempo estimado y el mapa.

## Diccionario de datos
| columna | descripción |
|---|---|
| id | número del lugar |
| nombre | nombre del lugar |
| latitud, longitud | coordenadas en grados decimales |
| fuente | de dónde se obtuvo el dato |


## Métodos
Ruta aleatoria (línea base), vecino más cercano, hill climbing y fuerza bruta (óptimo de referencia).
