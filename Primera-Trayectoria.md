# Primera trayectoria.
## Introducción.
Para realizar nuestra primera trayectoria vamos a realizar un control del Piero en velocidad, para posteriormente asignarle un conjunto de señales de velocidad con las que salir de la habitación. 

## Cinemática del vehículo diferencial.
Nuestro Piero es un vehículo diferencial, por tanto, el control de velocidades en velocidad lineal y angular se realiza mediante el control de velocidades de la rueda izquierda y derecha. Adicionalmente integraremos las velocidades lineal y angular para obtener la odometría del robot.

### MCI.
La implementación del modelo cinemático inverso en Simulink es la siguiente, donde d es la distancia entre ejes, que es nuestro robot es de 21cm. En este subsistema introducimos una velocidad lineal y angular deseada y obtenemos la velocidad del motor izquierdo y derecho que producen este efecto.

<img src="https://github.com/user-attachments/assets/e6fffc15-2ae5-44c5-8239-e7305f4478a8" alt="1" width="600">

### MCD.
La implementación del modelo cinemático directo en Simulink es la siguiente, donde d es la distancia entre ejes, que es nuestro robot es de 21cm. En este subsistema introducimos una velocidad de rueda izquierda y derecha y obtenemos la velocidad lineal y angular correspondiente.

<img src="https://github.com/user-attachments/assets/30d9c407-dfb5-4701-909c-7f6b5ddba959" alt="1" width="600">

### Odometría.
En este subsistema se implementa la integración de las velocidades lineal y angular de nuestro robot Piero y obtenemos a la salida la odometría del robot, en coordenada x,y, y orientación.

<img src="https://github.com/user-attachments/assets/729f6262-97c5-4328-9cbe-994932d14baf" alt="1" width="600">

### Controlador de velocidad
Con el control de velocidad de bucle cerrado ya creado, creamos ahora el subsistema PieroControladoV.

<img src="https://github.com/user-attachments/assets/46abda1f-e6df-4ef4-b833-b202f0d43195" alt="1" width="600">

## Control vehículo en velocidad.
Una vez explicada la cinemática y el control de velocidad en bucle cerrado de los motores creamos el siguiente modelo:

<img src="https://github.com/user-attachments/assets/e2cd2dd3-81b7-4c32-bb4b-67c1ec471b69" alt="1" width="600">

Este modelo agrupa todos los subsistemas de forma que para una consigna de velocidad lineal y angular, obtenemos la velocidad de motor izquierdo y derecho objetivo, se controlan con el bloque PieroControladoV y se vuelve otra vez a términos de velocidad lineal y angular para realizar la odometría. Adicionalmente tenemos un último bloque que nos permite visualizar el recorrido en coordenadas X e Y para realizar las simulaciones.

## Trayectoria en velocidad.
Ahora en vez de tener una única consigna, sustituimos la consigna constante por un escenario en el que tenemos diferentes consigna conforme transcurre el tiempo. Estas señales son en velocidad lineal y angular, por tanto, para hacer una trayectoria en el espacio, hay que calcular cuanto tiempo tiene que tener cada señal de velocidad para recorrer la distancia deseada.

<img src="https://github.com/user-attachments/assets/08c6fea9-5e1b-4d09-8c68-c13f65e10094" alt="1" width="600">

Este es el escenario con el que trabajamos:
<img src="https://github.com/user-attachments/assets/9da870b5-2601-401a-bf7f-caee9fef36de" alt="1" width="600">

## Prueba de la primera trayectoria.

La primera trayectoria programada consistía en avanzar en línea recta cuatro baldosas, girar a la izquierda, avanzar dos baldosas, girar a la derecha y avanzar dos baldosas.

https://github.com/user-attachments/assets/6895f223-01fa-4a8b-a52d-181753fe93e8

El comportamiento del robot en la primera trayectoria es muy bueno, estamos muy satisfechos con el control, pues es bastante preciso.