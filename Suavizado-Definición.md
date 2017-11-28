El suavizado de imágenes es un efecto muy usado en software grafico, generalmente para reducir el ruido y reducir el detalle. El efecto visual del filtro se asemeja a ver la imagen a travez de un un lente translucido. 

Las técnica de suavizado de las imágenes intentan eliminar el nivel de ruido presente en la imagen. En el proceso de formación de la imagen se ha generado ruido que se ha sumado a la señal. Este ruido se explica como una variable aleatoria que sigue una función de densidad determinada. El origen del ruido es múltiple y existen tres tipos básicos: 

* gaussiano
* impulsional
* multiplicatico

El ruido más común se origina en el proceso de captación al convertir los fotones en carga eléctrica, debido al carácter no determinista de esta transformación.

Este tipo de ruido se explica mediante el modelo de función de densidad normal o gaussiana. El segundo tipo de perturbación se consigue como consecuencia de la saturación de carga que recibe un píxel ya sea por exceso o por defecto. A este tipo de ruido se le denomina de ‘sal y pimienta’. La saturación se produce debido a la sensibilidad de las cámaras al infrarrojo y al encontrar sobre el escenario objetos que están calientes. Este segundo tipo de comportamiento se modela con una función de densidad de tipo impulsional. Por último, hay ruido generado por la falta de iluminación uniforme sobre la escena capturada. Este error es como si la imagen estuviera formada por la multiplicación de dos imágenes, por un lado la imagen que refleja la intensidad de iluminación sobre los objetos y de otro la función de refracción de los cuerpos vistos en la escena. A esta categoría de ruido se le relacionado con los filtros homomórficos.

[[https://github.com/username/repository/blob/master/img/octocat.png|alt=Imagen]]

** Filtro ** 
El filtrado es un tipo de operación que altera el valor de un píxel en función de los valores de los píxeles que le rodean, es por ello que a este tipo de procesamiento de la imagen también se le denomina procesamiento basado en la vecindad u operación de vecindad, en nuestro caso es un filtro lineal, en el que cada píxel en la imagen resultante tiene un valor igual al valor promedio de sus píxeles vecinos en la imagen de entrada en cada uno de los canales RGB.

La distancia del vecino depende del tamaño del kernel.