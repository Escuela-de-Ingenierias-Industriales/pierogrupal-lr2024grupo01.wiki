# Introducción.
Partimos del modelo de los motores estimado anteriormente, ahora realizaremos el control de los motores en velocidad pero en bucle cerrado. Para ello crearemos un modelo con realimentación y un controlador, lo simularemos y finalmente lo probaremos en el piero.

# Modelo.
El esquema general del modelo es este.

<img src="https://github.com/user-attachments/assets/75f98e67-8c7e-448f-8669-131c7bc68f0b" alt="model" width="600">

## Piero
El bloque Piero esta constituido del modelo obtenido en la identificación "PieroModel" que se ejecuta cuando se está simulando, y el bloque "Piero_HW" que se ejecuta cuando corremos el código en hardware.

<img src="https://github.com/user-attachments/assets/4cb65d69-548c-4ab5-9f85-be48d2846abe" alt="bloque Piero" width="600">

## BCcontroler
El bloque de BCcontroler es el siguiente:

<img src="https://github.com/user-attachments/assets/e6d0156b-53c7-468a-a0f6-d8c783b04c20" alt="bloque BCcontroler" width="600">

Ahora hacemos tune a los controladores. Estos controladores son discretos, con tiempo de muestreo de 0,01 segundos y con salida limitada entre -255 y 255. Realizando el tune de los controladores probamos distintas opciones, entre ellas un controlador PID, pero su funcionamiento es peor que el de otros controladores PI posibles, seguimos buscando el controlador PI más rápido posible con un overshoot de 0%. Tras finalizar la sintonización conseguimos los siguientes parámetros en ambos controladores.

![Imagen de WhatsApp 2025-01-21 a las 16 15 14_fbe0f286](https://github.com/user-attachments/assets/e4d12246-e74f-44be-b6b5-77e31ce02cf7)


<img src="https://github.com/user-attachments/assets/2ec95866-5987-41b9-82c4-c6443d92617b" alt="Parametros control" width="600">
![Imagen de WhatsApp 2025-01-21 a las 16 15 14_fbe0f286](https://github.com/user-attachments/assets/5024c327-4233-4b67-887f-1cf7d1f85e32)

Nuestros controladores son PI, con las siguientes ganancias, para el motor izquierdo y el derecho respectivamente.

<img src="https://github.com/user-attachments/assets/2e914d24-e093-4f52-bcc8-2cb163862c17" alt="Parametros control izq" width="800">

# Simulación.
Para una consigna de -0.2 m/s en cada rueda obtenemos la siguiente simulación de 5 segundos con error y salida respectivamente:

<img src="https://github.com/user-attachments/assets/3abdc996-4dc2-46ac-87e6-1df0c4cbe6b4" alt="error" width="800">


# Funcionamiento real.
Comprobamos que funciona el control como se esperaba, en este video visualizamos el error de la velocidad. Sigue la consigna de -0.2m/s en cada motor, el control actúa rápidamente para que el error tienda a 0. Cuando se perturba la rueda frenándola aumenta el error y cuando se libera el error vuelve rápidamente a 0.
Estamos bastante satisfechos con el control y la respuesta obtenida en ambos motores.


https://github.com/user-attachments/assets/182e8c88-cea7-4b63-8799-e7a8add9a7d9

