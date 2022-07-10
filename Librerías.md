## [Face Recognition](https://pypi.org/project/face-recognition/)
Esta librería de Python nos permite reconocer e indentificar los rostros de las imagenes que se están utilizando. Las funciones más importantes para este proyecto son **face_encodings** y **face_distance**. La primera función nos permite generar 128 vectores caracteristicos por imagen que representa el contenido de cada una. La segunda función nos permite encontrar la diferencia entre una imagen y una lista de imagenes mediante la distancia de los vectores característicos. Con estas dos funciones podemos armar estructuras que nos permitirán cumplir con el objetivo del proyecto.

## [Rtree](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KDTree.html)
Esta librería es utilizada para facilitar la implementación de la estructura Rtree que necesitamos para realizar las busquedas con KNN con índice de tipo RTree. La función más importante para este proyecto fue **nearest** que nos permite encontrar los K vecinos más cercanos. La construcción de su índice tiene como base la librería [libspatialindex](https://libspatialindex.org/en/latest/). Para utilizar las funcionalidades de esta libreria tuvimos que especificar ciertas propiedades:

* Definir la dimensionalidad en 128 por los vectores característicos de Face_recognition.
* Definir un número máximo de sub elementos por conjunto (M = 3) por los vectores característicos de Face_recognition.

Luego de crear el índice, insertamos los datos con dimensión 128. Que vendrían a ser codificaciones generadas por **Face Recognition**. 

<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/rtree.png" alt>
    <em>Visualización de un Rtree en 3 dimensiones</em> <br>
    Fuente: <em>https://www.researchgate.net/publication/337618916_Optimizing_and_accelerating_space-time_Ripley_%27s_K_function_based_on_Apache_Spark_for_distributed_spatiotemporal_point_pattern_analysis/figures?lo=1</em> 

</p>

### KNN Search
Esta librería tiene implementado la función [`nearest`](https://rtree.readthedocs.io/en/latest/class.html). Por debajo esta función realiza una búsqueda la búsqueda entre los K vecinos más cercanos independiente de qué tan lejos o cerca estén.

La librería no tiene implementado `Range Search`. 

## [Sklearn](https://scikit-learn.org/stable/)

### [PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
El método de descomposición de Sklearn nos ayuda a reducir la dimensionalidad de un vector usando _Singular Value Decomposition_ de nuestros datos para redimensionarlos en un dimensionalidad más baja. Cabe resaltar que los datos no se reescalan, _no es un estandarización_. Sino que nuestros datos se centran en la cantidad de dimensiones que le indiquemos para cada característica original de los datos de entrada. 
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/pca.png" alt>
    <em>Visualización de una reducción PCA</em> <br>
    Fuente: <em>https://www.researchgate.net/publication/329160047/figure/fig1/AS:962647923118114@1606524558642/Example-of-dimensionality-reduction-of-linear-and-nonlinear-data-by-PCA-The-same.png</em> 
</p>


### [Standard Scaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html) 
Este método es utilizado estandarizar nuestros datos. Se estandarizan las características de esta forma

<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
<img src=" http://chart.apis.google.com/chart?cht=tx&chl=z=\frac{(x-u)}{s}" alt>
<p>
s: Desviación estándar, u: Media.  
Se elimina la media y se escala usando la varianza. \
La estadarización siempre buscará que los datos este en el orden de entre 0 y 1. Pero con las misma dimensiones que las originales.
Es útil estadarizar los datos porque, en algunos casos, para muchos estimadores(como el PCA), si es que los datos no se estadarizan puede que la funcionen mal. 

### [KDTree](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KDTree.html)
Es una estructura de datos que particiona sus espacios en Espacios Euclidianos para organizar puntos de $k$ dimensiones. Este árbol es un caso especial de los árboles BSP. 
<p style="display:block; margin-left:auto; margin-right:auto; width:50%" >
    <img src="./img/kdtree.png" alt>
    <em>Visualización de una KDTree</em> <br>
    Fuente: <em>https://www.researchgate.net/figure/An-example-two-dimensional-k-d-tree-k-2-built-from-nodes-a-through-h-Dividing-planes_fig2_314298746</em> 
</p>

En este caso lo utilizamos porque es una estructura de datos muy eficiente para atacar el problema de _K Nearest Neighbors_. 

#### KNN Search
Esta librería implementa la búsqueda de los vecinos más cercanos en la función [`query`](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KDTree.html#sklearn.neighbors.KDTree.query). Y realiza la búsqueda los K vecinos más cercanos en arbol que se construye, por default utiliza la métrica de distancia euclidiana. 


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=z=\frac{(x-u)}{s}
