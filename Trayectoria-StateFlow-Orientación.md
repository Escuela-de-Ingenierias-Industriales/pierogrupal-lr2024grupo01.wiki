# Segunda Trayectoria

## Introducción

Para esta segunda trayectoria se tratará de añadir un control a la velocidad angular mediante la orientación, consiguiendo así una velocidad angular más precisa y adecuada. Para ello, se reutilizará el modelo empleado en la primera trayectoria.

## Stateflow base
Partimos de este diagrama de estados para sustituir el escenario en el que introducíamos velocidad lineal y angular

![image](https://github.com/user-attachments/assets/9a3ad969-323e-462a-889a-37517a88e42b)

## Esquema

El esquema final que se ha usado es el siguiente:

![image](https://github.com/user-attachments/assets/81367ddb-65c5-4ad9-9c75-bcd083022823)
Como se puede ver en este esquema se ha añadida un controlador que será el que nos consiga la velocidad angular del sistema, para ello usará una orientación deseada que le brindará el bloque de StateFlow.


### Controlador

Para el controlador se ha usado un tipo P, procurando conseguir una respuesta suficientemente eficaz y sin overshoot para conseguir unos giros rápidos y fluidos, sin ser la velocidad demasiado excesiva. Los parámetros de este controlador son los siguiente:

<img src="https://github.com/user-attachments/assets/c3cee01a-0164-47e2-b28e-26ee83433717" alt="1" width="600">


Obteniendo la siguiente respuesta ideal:


<img src="https://github.com/user-attachments/assets/5f452498-66ac-4f2c-832b-5894c0a7e3ef" alt="1" width="600">
<img src="https://github.com/user-attachments/assets/e20a277c-33d0-4c58-94e8-b70278843fed" alt="0.7" width="400">

Como se puede observar con un controlador tipo P parece suficiente para tener un controlador eficiente, no sería efectivo el uso de un PID, ya que, este se usa principalmente cuando se tienen señales con mucha variación.

### StateFlow

En este bloque se buscará seguir una trayectoria deseada, usando para ello un control de velocidad lineal y orientación, el proceso seguido sería al siguiente:

<img src="https://github.com/user-attachments/assets/98739c4c-1181-4ec9-902c-71953165dcf5" alt="1" width="600">

Como se puede ver las salidas de este bloque vendrían dadas por el estado en el que se encuentre, siendo estas velocidad lineal y orientación.


# Resultados

El resultado conseguido en simulación es el siguiente:

<img src="https://github.com/user-attachments/assets/0a2568bc-935b-4dbb-a6dd-b9cf5265b51d" alt="1" width="600">

Como se puede observar la simulación consigue hacer de forma satisfactoria la trayectoria

En cuanto a la implementación en el PIER2D2 se podrá observar su correcto funcionamiento en los apartados de [PurePursuit](Trayectorias-Pure-Pursuit#resultados-Matlab), donde se utiliza el control realizado en este apartado
