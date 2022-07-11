## Face Recognition
Esta librería de Python nos permite reconocer e indentificar los rostros de las imagenes que se están utilizando. Las funciones más importantes para este proyecto son **face_encodings** y **face_distance**. La primera función nos permite generar 128 vectores caracteristicos por imagen que representa el contenido de cada una. La segunda función nos permite encontrar la diferencia entre una imagen y una lista de imagenes mediante la distancia de los vectores característicos. Con estas dos funciones podemos armar estructuras que nos permitirán cumplir con el objetivo del proyecto.

## Rtree
Esta librería es utilizada para facilitar la implementación de la estructura Rtree que necesitamos para realizar las busquedas con KNN con indice de tipo RTree. La función más importante para este proyecto fue **nearist** que nos permite encontrar los K vecinos más cercanos. Para utilizar las funcionalidades de esta libreria tuvimos que especificar ciertas propiedades:
* Definir la dimensionalidad en 128 por los vectores característicos de Face_recognition.
* Definir un número máximo de sub elementos por cojunto (M = 3) por los vectores característicos de Face_recognition.
