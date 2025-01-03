# **Introducción**

Para esta función se intentará que el PIER2D2 sea capaz de seguir una trayectoria dada a partir de unos waypoints establecidos en esta.
Para ello se hará uso de los controles de velocidad lineal y angular hechos previamente, a los que se añadirán unos bloques de Pure Pursuit. Estos bloques serán tanto uno brindado por la propia herramienta de Simulink, como otro creado por programación de Matlab, la diferencia principal entre estos será el método de control usado y, es que para el bloque de Simulink se usará control por velocidades lineales y angulares y para el bloque de Matlab se usará control por velocidad lineal y orientación.

# **Modelo PurePursuit Simulink**

## Esquema

![image](https://github.com/user-attachments/assets/51551fe6-160a-4a83-ada3-748e77a7a891)

Como se puede ver en la imagen tenemos el esquema de control de velocidad al que se le añaden dos bloques que son los siguientes:

![image](https://github.com/user-attachments/assets/dab2c839-2f98-43ee-b9af-b4638b22fc45)

Bloque con los waypoints marcados en la trayectoria

![image](https://github.com/user-attachments/assets/4fac6122-2578-4b09-a09e-13403b110deb)

Bloque PurePursuit de Simulink, en este bloque tenemos como entradas la pose del PIER2D2 y los waypoints del bloque anterior y como salidas nos da velocidad lineal, angular y orientación, en nuestro caso no se usará la salida de orientación porque el control que este bloque hace de orientación no es demasiado bueno
Dentro de este mismo bloque hemos elegido la siguiente configuración:

<img src="https://github.com/user-attachments/assets/fb76905c-2fdc-4f38-9e8b-b63457a30dc3" alt="1" width="500">

Donde se usan como parámetros la velocidad lineal deseada, una velocidad angular máxima y la distancia de look out.

## Resultados

El resultado obtenido en simulación es el siguiente:

<img src="https://github.com/user-attachments/assets/8e72dadd-d59a-49f4-8c73-96a436ff0113" alt="1" width="600">

Como se puede ver realiza correctamente la trayectoria hasta el punto final, donde es incapaz de seguir la trayectoria correctamente.

El resultado obtenido en el PIER2D2 es similar al obtenido en la [trayectoria final evita obstáculos](Trayectoria-Evita-Obstáculos#Resultado), ya que para este modelo se uso como base este bloque. 

# **Modelo Pure Pursuit Matlab**

## Esquema

![image](https://github.com/user-attachments/assets/67c69228-92f0-41b6-af7c-cc2b6b592fb7)

En este caso como se puede ver en la imagen se realizará control por orientación usando el controlador y [modelo de control por orientación](Trayectoria-StateFlow-Orientación#Esquema) previamente hecho. Además a este modelo se le añadirán un bloque con los waypoints de la trayectoria, un bloque de función de Matlab que hará la función de Pure Pursuit y una memoria para este.

![image](https://github.com/user-attachments/assets/e8919cf7-3521-431b-8d99-aec2a1d669c1)

El bloque de función tendrá como entradas la pose del PIER2D2, los propios waypoints y la entrada de memoria necesaria para llevar el conteo de la variable auxiliar usada en este. Como salidas tendrá la velocidad lineal, la orientación necesaria y la variable auxiliar usada para que la guarde la memoria.

El código del bloque de función es el siguiente: 

![image](https://github.com/user-attachments/assets/138f6448-d5b1-4d6f-8ccc-fb5ed10ad4ee)

donde con el uso de la variable i, el código hace un barrido haciendo que el PIER2D2 se acerque al waypoint más cercano, y se oriente correctamente hacia este.

## Resultados Matlab

En la simulación se obtuvo el siguiente resultado:

<img src="https://github.com/user-attachments/assets/d6a42d39-eb28-4d34-bfb0-4070d0b05859" alt="1" width="600">

Como se puede observar este consigue seguir de manera correcta la trayectoria.

El el PIER2D2 se obtuvo el siguiente resultado:


https://github.com/user-attachments/assets/50ff17f5-351a-4f98-b081-771bc696578e


# Conclusión

Como se puede ver hemos obtenido resultados satisfactorios con ambos tipos de modelo, una vez conseguido realizarlos solo nos quedará añadir la capacidad de evitar obstáculos para conseguir que este sea capaz de completar trayectorias de forma eficaz.
