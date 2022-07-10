## Dataset
Utilizamos un dataset con imágenes de rostros etiquetados. Este dataset contiene 13000 imágenes de rostros de personajes conocidos. Fue utilizado en la conferencia ICCV 2019. [Enlace](http://vis-www.cs.umass.edu/lfw/)
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/dataset.png" width="500" alt> <br>
    <em>Dataset Labeled Faces in the Wild Home, utilizado en ICCV 2019</em> <br>
    Fuente: <em>http://vis-www.cs.umass.edu/lfw/</em> 
</p>

## Preprocesamiento de datos
En primer lugar, primero debemos reconocer la estructura de nuestro dataset. Todos los datos se encuentran en etiquetados por nombre de carpeta y nombre de imagen. Los nombres de las carpetas tienen los nombres de las personas que se encuentran ahí. Cada carpeta contiene una o más imágenes de la misma persona. De acuerdo, entonces ya tenemos identificado cuales serán nuestras etiquetas.  \
\
Luego, debemos realizar la codificación de los rostros en cada imagen dentro del dataset, y guardar esta codificación con la etiqueta respectiva. \
\
Por lo tanto, guardamos los datos en un archivo `.csv` por la rapidez a la que podemos acceder a ellos con la librería Pandas. \
La extracción fue realizada [aquí](https://github.com/renatoseb/bd2-proyecto-3/blob/main/experimentos/extract_encodings.ipynb). Se utilizó el servicio Kaggle, debido al uso de gpu para acelerar la extracción de los datos. \
\
El archivo `.csv` resultante es [este](https://github.com/renatoseb/bd2-proyecto-3/blob/main/experimentos/encodings.csv). Contiene 129 columnas debido a las 128 dimensiones de las codificaciones de los rostros, y una columna más para guardar la etiqueta del rostro. 

### Preprocesamiento PCA
Ahora que tenemos los datos guardados, podemos fácilmente obtenerlos en un Dataframe y podremos trabajar con ellos de una forma rápida y eficiente para realizar la reducción de dimensiones de nuestro datos. Es importante recordar que las codificaciones tienen el tamaño de un vector de _128 dimensiones_. \
\
Primero, estadarizamos los datos en una dimension de entre 0 y 1. 
```python
scaler = StandardScaler()
scaler.fit(encodings_values)
encodings_normalized = scaler.transform(encodings_values)
```
Luego, con los datos ya estadarizados, reducimos la dimensión de los vectores
```python
pca_dims = 64
pca = PCA(n_components=pca_dims)
pca.fit(encodings_normalized)
encodings_pca = pca.transform(encodings_normalized)
```
Seteamos la dimensión reducida en 64. Porque si es que reducimos los datos una dimensión menor a 20 dimensiones, codificaciones pueden perder información relevante de los rostros. Mientras más baja sea la dimensión, mayor en las perdida de información. 

### Creación de índice RTree
Necesitamos crear los índices con los datos reducidos con PCA y los datos sin reducción. Además en la experimentación vamos a realizar pruebas con diferentes cantidades de datos. (N = 100, 200, 400, 800, 1600, 3200, 6400 y 12800).
En la carpeta experimentos encontrará una carpeta con todos los índices llamada [indexes](https://github.com/renatoseb/bd2-proyecto-3/tree/main/experimentos/indexes). 

## Algoritmos KNN
Ahora que tenemos los datos preprocesados podemos pasar experimentar y comparar con los diferentes algoritmos implementados. 

### KNN Search
```python
def KNN_search(Q, k, data, n = -1):
    result = []
    q = PriorityQueue()
    for index, row in enumerate(data):
        dist = ED(Q, row)
        q.put((dist, index))
        if n != -1 and index == n:
            break
     
    result = list(q.queue)
    result_indexes = [x[1] for x in result]
    return result_indexes[:k]
```

### KNN RTree
```python
def KNN_rtree(Q, k, data = [], n = -1, pca_ = False):
    if n != -1:
        index_name = f"indexes/encodings_index_{n}"
    else:
        index_name = f"indexes/encodings_index"
    
    if pca_:
        index_name += "_pca"
        idx = index.Index(index_name, properties=index_property_pca)
    else:
        idx = index.Index(index_name, properties=index_property)
        
    res = list(idx.nearest(coordinates=tuple(Q), num_results=k))
    return res
```

### KNN-HighD
```python
def KNN_KDTree(Q, k, data, n = -1):
    if n != -1:
        kd_tree = KDTree(data[:n])
    else:
        kd_tree = KDTree(data)
    
    result = kd_tree.query([Q], k)
    return result[1][0]
```

## Experimentos

### KNN-Search 
K = 8, PCA = NO, N=Todo el dataset
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/all-knn-search-.png"  alt> <br>
    <em>Visualización de resultado del algoritmo KNN-Search</em> <br>
</p>

### KNN-RTree
K = 8, PCA = NO, N=Todo el dataset
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/all-knn-rtree.png"  alt> <br>
    <em>Visualización de resultado del algoritmo KNN-RTree</em> <br>
</p>

### KNN-KDTree
K = 8, PCA = SÍ, N=Todo el dataset
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/all-knn-kdtree.png"  alt> <br>
    <em>Visualización de resultado del algoritmo KNN-KDTree</em> <br>
</p>

Como podemos ver los 3 algoritmos retornan el mismo resultado pero con diferentes tiempos de consulta. 

## Experimentos PCA
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/all-knn-search-pca.png"  alt> <br>
    <em>Visualización de resultado del algoritmo KNN-Search-PCA</em> <br>
</p>

<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/all-knn-rtree-pca.png"  alt> <br>
    <em>Visualización de resultado del algoritmo KNN-RTree-PCA</em> <br>
</p>
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/all-knn-kdtree-pca.png"  alt> <br>
    <em>Visualización de resultado del algoritmo KNN-KDTree-PCA</em> <br>
</p>
Aquí los resultados son un poco diferentes en cada uno de los experimentos. Esto debido a que la dimensión real de los vectores característicos de las representaciones de la caras es 128. Y en estos métodos han sido reducidos a 64 dimensiones. 

## Experimentos con diferentes N
Ejecutamos todos los algoritmos con diferentes tamaños de datos. Esto para poder visualizar si es la cantidad de datos afecta en la eficiencia de los algoritmos. 

| Tiempo en segundos | KNN-Secuencial | KNN-RTree | KNN-HighD |
| ------------------ | -------------- | --------- | --------- |
| N = 100            | 0.09           | 0.08      | 0.08      |
| N = 200            | 0.09           | 0.16      | 0.16      |
| N = 400            | 0.18           | 0.12      | 0.09      |
| N = 800            | 0.17           | 0.09      | 0.1       |
| N = 1600           | 0.14           | 0.1       | 0.14      |
| N = 3200           | 0.19           | 0.09      | 0.13      |
| N = 6400           | 0.29           | 0.1       | 0.18      |
| N = 12800          | 0.6            | 0.12      | 0.33      |

<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/plots.png"  alt> <br>
    <em>Visualización de tiempos entre KNN-Secuencial, KNN-RTree, KNN-HighD</em> <br>
</p>

Para ver todo el proceso de experimentación y todos los resultados. Visitar el notebook [experimentos.ipynb](https://github.com/renatoseb/bd2-proyecto-3/blob/main/experimentos/experimentation.ipynb). 