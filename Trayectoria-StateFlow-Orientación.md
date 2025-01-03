# Segunda Trayectoria

## Introducción

Para esta segunda trayectoria se tratará de añadir un control a la velocidad angular mediante la orientación, consiguiendo así una velocidad angular más precisa y adecuada. Para ello, se reutilizará el modelo empleado en la primera trayectoria.

## Esquema

El esquema final que se ha usado es el siguiente:

![image](https://github.com/user-attachments/assets/cc75ae80-0f9a-4045-a531-3056d34ee397)

Como se puede ver en este esquema se ha añadida un controlador que será el que nos consiga la velocidad angular del sistema, para ello usará una orientación deseada que le brindará el bloque de StateFlow.


### Controlador

Para el controlador se ha usado un tipo P, procurando conseguir una respuesta suficientemente eficaz y sin overshoot para conseguir unos giros rápidos y fluidos, sin ser la velocidad demasiado excesiva. Los parámetros de este controlador son los siguiente:

<img src="https://github.com/user-attachments/assets/9d685cbf-fa51-490d-a088-5d52b660fd7c" alt="1" width="600">


Obteniendo la siguiente respuesta ideal:


<img src="https://github.com/user-attachments/assets/b839ccd6-1648-4ac6-8a78-cd315b829089" alt="1" width="600">
<img src="https://github.com/user-attachments/assets/abbc89ea-53f5-4fc4-923a-5c7e9c3bdaa4" alt="0.7" width="400">

Como se puede observar con un controlador tipo P parece suficiente para tener un controlador eficiente, no sería efectivo el uso de un PID, ya que, este se usa principalmente cuando se tienen señales con mucha variación.

### StateFlow

En este bloque se buscará seguir una trayectoria deseada, usando para ello un control de velocidad lineal y orientación, el proceso seguido sería al siguiente:


<img src="https://github.com/user-attachments/assets/c9b4f014-370f-402d-8716-00ddbef057af" alt="1" width="600">

Como se puede ver las salidas de este bloque vendrían dadas por el estado en el que se encuentre, siendo estas velocidad lineal y orientación.


# Resultados

El resultado conseguido en simulación es el siguiente:

<img src="https://github.com/user-attachments/assets/5aa597a8-7ecc-49b9-82db-c0449e9ceec0" alt="1" width="600">

Como se puede observar la simulación consigue hacer de forma satisfactoria la trayectoria

En cuanto a la implementación en el PIER2D2 se podrá observar su correcto funcionamiento en los apartados de [PurePursuit](Trayectorias-Pure-Pursuit#resultados-Matlab), donde se utiliza el control realizado en este apartado
