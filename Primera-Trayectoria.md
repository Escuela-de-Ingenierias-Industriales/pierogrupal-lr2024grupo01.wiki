# Primera trayectoria.
## Introducción.
Para realizar nuestra primera trayectoria vamos a realizar un control del Piero en velocidad, para posteriormente asignarle un conjunto de señales de velocidad con las que salir de la habitación. 

## Cinemática del vehículo diferencial.
Nuestro Piero es un vehículo diferencial, por tanto, el control de velocidades en velocidad lineal y angular se realiza mediante el control de velocidades de la rueda izquierda y derecha. Adicionalmente integraremos las velocidades lineal y angular para obtener la odometría del robot.

### MCI.
La implementación del modelo cinemático inverso en Simulink es la siguiente, donde d es la distancia entre ejes, que es nuestro robot es de 21cm. En este subsistema introducimos una velocidad lineal y angular deseada y obtenemos la velocidad del motor izquierdo y derecho que producen este efecto.

<img src="https://github.com/user-attachments/assets/c752890b-36cc-4c95-8eb1-0b021ca4aa52" alt="1" width="600">

### MCD.
La implementación del modelo cinemático directo en Simulink es la siguiente, donde d es la distancia entre ejes, que es nuestro robot es de 21cm. En este subsistema introducimos una velocidad de rueda izquierda y derecha y obtenemos la velocidad lineal y angular correspondiente.

<img src="https://github.com/user-attachments/assets/c99170d1-d845-49ea-a802-2e74f4d1985c" alt="1" width="600">

### Odometría.
En este subsistema se implementa la integración de las velocidades lineal y angular de nuestro robot Piero y obtenemos a la salida la odometría del robot, en coordenada x,y, y orientación.

<img src="https://github.com/user-attachments/assets/46489e33-8122-4351-a12d-db334f849182" alt="1" width="600">

### Controlador de velocidad
Con el control de velocidad de bucle cerrado ya creado, creamos ahora el subsistema PieroControladoV.

<img src="https://github.com/user-attachments/assets/167f9e58-1c80-41d1-a513-1c91a81afdb6" alt="1" width="600">

## Control vehículo en velocidad.
Una vez explicada la cinemática y el control de velocidad en bucle cerrado de los motores creamos el siguiente modelo:

<img src="https://github.com/user-attachments/assets/93f7dea1-a484-4eec-92c3-b68853ca5058" alt="1" width="600">

Este modelo agrupa todos los subsistemas de forma que para una consigna de velocidad lineal y angular, obtenemos la velocidad de motor izquierdo y derecho objetivo, se controlan con el bloque PieroControladoV y se vuelve otra vez a términos de velocidad lineal y angular para realizar la odometría. Adicionalmente tenemos un último bloque que nos permite visualizar el recorrido en coordenadas X e Y para realizar las simulaciones.

# Funcionamiento (Círculo en 10s):

https://github.com/user-attachments/assets/8ccfc8c8-c5db-40c7-b06b-9dfad72b1abf

## Trayectoria en velocidad.
Ahora en vez de tener una única consigna, sustituimos la consigna constante por un escenario en el que tenemos diferentes consigna conforme transcurre el tiempo. Estas señales son en velocidad lineal y angular, por tanto, para hacer una trayectoria en el espacio, hay que calcular cuanto tiempo tiene que tener cada señal de velocidad para recorrer la distancia deseada.

<img src="https://github.com/user-attachments/assets/7f282fe8-f28f-4cee-adfb-ef180e9b38ba" alt="1" width="600">

Este es el escenario con el que trabajamos:

<img src="https://github.com/user-attachments/assets/d2e01bb9-d8e5-440e-8de6-33632cf04ecc" alt="1" width="600">

## Prueba de la primera trayectoria.

La primera trayectoria programada consistía en avanzar en línea recta cuatro baldosas, girar a la izquierda, avanzar dos baldosas, girar a la derecha y avanzar dos baldosas.

https://github.com/user-attachments/assets/2a3aff37-502a-4380-9d05-79df22f6d5aa

El comportamiento del robot en la primera trayectoria es muy bueno, estamos muy satisfechos con el control, pues es bastante preciso.