El objetivo del control de bucle abierto es conseguir que el pier2d2 siga una trayectoria lo más recta posible.

# Modelo

<img src="https://github.com/user-attachments/assets/f91e7537-8ecf-4ae5-910f-5729b0785f35" alt="Modelo Control BA" width="600">

# Subsistemas
## Control BA
El subsistema consiste en el siguiente esquemático:

<img src="https://github.com/user-attachments/assets/4d9b50e4-2440-4af0-af7d-5030b555e2d0" alt="Subsistema Control BA" width="600">

La velocidad se introduce en m/s y mediante las look-up tables se transforma en una señal PWM que se manda a los motores ya que así es como funcionan. Los valores de las tablas se obtienen del bloque de [Rampa motores](Control-BA#rampa-motores).

Look-up table rueda izquierda:

<img src="https://github.com/user-attachments/assets/5e82a3b7-42f0-4eab-a597-3a58efbe0ce1" alt="Look-up table izquierda" width="600">

Look-up table rueda derecha:

<img src="https://github.com/user-attachments/assets/463d26f8-1513-4b3e-8528-10fdf5b906f8" alt="Look-up table derecha" width="600">

## Piero Hardware
Este subsistema consta de otros 2 bloques:

### Motores
Este bloque es el mismo que el explicado en el piero evita obstáculos ([Motores](Piero-esquiva-obstáculos#motores)) solo que ahora recibe la velocidad en PWM del subsistema de control BA.

### Medidor velocidad
Este bloque recibe valores de los encoders de los motores y los transforma a m/s para mandarselos al bloque [Rampa motores](Control-BA#rampa-motores). Para ello ha hecho falta medir el diámetro de las ruedas y medir cuanto miden los encoders cuando una rueda da una vuelta.

<img src="https://github.com/user-attachments/assets/0c4500d6-6b1f-4949-848a-05f21989e63e" alt="Look-up table derecha" width="600">

# Otros modelos
## Rampa motores

<img src="https://github.com/user-attachments/assets/39ea984b-b93f-4cf5-a04b-fc4d9fb9d273" alt="Modelo rampa motores" width="600">

Este modelo recibe un escenario como el de la siguiente imagen:

<img src="https://github.com/user-attachments/assets/b44a81cf-e9f3-4b14-9db4-996a1ee32a68" alt="Escenario rampa motores" width="600">

Este escenario acelera las ruedas progresivamente de 0 a 255 y luego reduce la velocidad y las invierte hasta llegar a -254 para, por último, volver a 0. Estos valores de velocidad en PWM entran en el bloque de [Motores](Piero-esquiva-obstáculos#motores) para que se muevan y entonces el bloque [Medidor de velocidad](Control%20BA#medidor-velocidad) devuelve la velocidad en m/s y se crea un archivo VPWM que contiene una tabla que relaciona los valores de PWM con los valores en m/s. Estos valores son los que se introduce en las look-up tables del apartado de [Control BA](Control%20BA#control-BA).