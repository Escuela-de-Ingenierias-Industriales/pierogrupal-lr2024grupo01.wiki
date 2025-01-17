El objetivo del control de bucle abierto es conseguir que el pier2d2 siga una trayectoria lo más recta posible.

# Modelo

<img src="https://github.com/user-attachments/assets/dbe91eab-f674-4ea7-8fda-a8ae220dc2a1" alt="Modelo Control BA" width="600">

# Subsistemas
## Control BA
El subsistema consiste en el siguiente esquemático:

<img src="https://github.com/user-attachments/assets/3a3e91bc-1b15-426b-be7d-1d569b8d51cd" alt="Subsistema Control BA" width="600">

La velocidad se introduce en m/s y mediante las look-up tables se transforma en una señal PWM que se manda a los motores ya que así es como funcionan. Los valores de las tablas se obtienen del bloque de [Rampa motores](Control-BA#rampa-motores).

Look-up table rueda izquierda:

<img src="https://github.com/user-attachments/assets/bd978c1d-efe7-4560-bd37-a206c7a8e7f8" alt="Look-up table izquierda" width="600">

Look-up table rueda derecha:

<img src="https://github.com/user-attachments/assets/1c5f6a4f-41b9-47ee-817a-6a43c9d6f141" alt="Look-up table derecha" width="600">

## Piero Hardware
Este subsistema consta de otros 2 bloques:

### Motores
Este bloque es el mismo que el explicado en el piero evita obstáculos ([Motores](Piero-esquiva-obstáculos#motores)) solo que ahora recibe la velocidad en PWM del subsistema de control BA.

### Medidor velocidad
Este bloque recibe valores de los encoders de los motores y los transforma a m/s para mandarselos al bloque [Rampa motores](Control-BA#rampa-motores). Para ello ha hecho falta medir el diámetro de las ruedas y medir cuanto miden los encoders cuando una rueda da una vuelta.

<img src="https://github.com/user-attachments/assets/0de718bf-ef3d-4fca-886e-0d8ff996ee49" alt="Look-up table derecha" width="600">

# Otros modelos
## Rampa motores

<img src="https://github.com/user-attachments/assets/73dd6102-b4f3-4293-be21-1852114b1d8c" alt="Modelo rampa motores" width="800">

Este modelo recibe un escenario como el de la siguiente imagen:

<img src="https://github.com/user-attachments/assets/2f422ed8-517a-407b-8d7b-b13207c16b42" alt="Escenario rampa motores" width="600">

Este escenario acelera las ruedas progresivamente de 0 a 255 y luego reduce la velocidad y las invierte hasta llegar a -254 para, por último, volver a 0. Estos valores de velocidad en PWM entran en el bloque de [Motores](Piero-esquiva-obstáculos#motores) para que se muevan y entonces el bloque [Medidor de velocidad](Control%20BA#medidor-velocidad) devuelve la velocidad en m/s y se crea un archivo VPWM que contiene una tabla que relaciona los valores de PWM con los valores en m/s. Estos valores son los que se introduce en las look-up tables del apartado de [Control BA](Control%20BA#control-BA).

# Vídeo de Funcionamiento BA:

https://github.com/user-attachments/assets/929c762f-18bb-4c7f-b938-aeaf7fcbe67e

