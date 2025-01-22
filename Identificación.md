# Introducción.
Este apartado trata de obtener la función de transferencia de nuestro sistema de motores real, para ello recogeremos la información de salida del sistema, en respuesta a una señal de entrada conocida. Empleando la herramienta de Matlab identificación de sistemas estimaremos una función de transferencia para tener un modelo de nuestro sistema de motores con el que simular y sintonizar nuestros controladores.

# Proceso.
## Modelo empleado.
Este es el modelo que emplearemos para generar la señal de entrada y recoger la información de salida.

<img src="https://github.com/user-attachments/assets/33cc4e5a-57ea-4ccd-99ab-48de81bd92b8" alt="Modelo motores " width="800">

## Generación de señal de estímulos.
El primer paso para generar el modelo de nuestros motores es obtener la respuesta de nuestro sistema real a una señal conocida. Para ello se estimularán nuestros motores con una señal de entrada de escalones. La generamos en Matlab a través del siguiente escenario:

<img src="https://github.com/user-attachments/assets/24a97c93-1872-4849-994c-25c193758ed1" alt="Escenario pulso" width="800">

## Almacenamiento de la señal de salida.
La respuesta a la señal de salida se almacena en el workspace de Matlab. Este workspace lo salvamos en "Data" para posteriormente trabajar con las herramientas pertinentes.

## Herramienta de identificación de sistemas.
Esta es la interfaz de la herramienta con la cual generaremos un modelo de nuestros motores.

<img src="https://github.com/user-attachments/assets/d3b742de-44bf-43f6-833c-a9b0e265fd88" alt="herramienta identificacion" width="600">

Importaremos los datos obtenidos anteriormente y preprocesaremos los datos para solo emplear tramos significativos en la generación del modelo. Hay que tener en cuenta que se realiza tanto para el motor izquierdo como para la derecho.

<img src="https://github.com/user-attachments/assets/9ca42906-bbbe-4540-9b23-edc3dcd0bbad" alt="Preproc" width="600">

Una vez tenemos los datos importados correctamente, estimamos funciones de transferencia para cada uno de los motores. Estimaremos funciones de transferencia de un polo, de dos polos y de un cero y dos polos.

### Visualización de datos.

<img src="https://github.com/user-attachments/assets/99292f21-0c36-4cb0-a869-338397689e8d" alt="1polo izq" width="600">

### Función de un polo.

<img src="https://github.com/user-attachments/assets/70065f63-536f-4986-948b-e1e5fff05e82" alt="1polo" width="600">

### Función de dos polos.

<img src="https://github.com/user-attachments/assets/1e548e31-6a6a-4a0f-8d2c-f3a5f068afa1" alt="20" width="600">

### Función de dos polos y un cero.

<img src="https://github.com/user-attachments/assets/89f49ba0-efb6-4544-b70d-9dc9e389a2e5" alt="21" width="600">

### Comportamiento de funciones de transferencia
Se observa el comportamiento de estas funciones en las zonas más relevantes, que son las subidas y las bajadas siguiente una consigna escalonada.
#### Rueda izquierda
donde la azul es la función con dos polos y un cero, la verde dos polos sin ceros y la roja un polo sin ceros.

<img src="https://github.com/user-attachments/assets/c436d9c5-20f0-4ffa-89b4-d6111a118011" alt="21" width="600">
<img src="https://github.com/user-attachments/assets/c9ee07ab-badb-423a-8d6f-b10befecd71b" alt="21" width="600">

#### Rueda derecha
donde la rosa es la función con dos polos y un cero, la morado dos polos sin ceros y la azul un polo sin ceros.

<img src="https://github.com/user-attachments/assets/ce96a30c-65a2-4449-924b-8268488549ff" alt="21" width="600">
<img src="https://github.com/user-attachments/assets/0e5a26d0-aa8c-40cb-a9c8-9bd04dd672ec" alt="21" width="600">

### Elección del modelo.

Para elegir el modelo tenemos que llegar a un compromiso entre complejidad y lo buena que es la estimación. En este caso se seleccionarán las funciones con dos polos y ningún cero. Con estas funciones de transferencia crearemos el modelo de los motores en Simulink que emplearemos para simular y sintonizar los controladores. Finalmente generamos el siguiente subsistema, "PieroModel".

<img src="https://github.com/user-attachments/assets/7c607072-7c48-4738-a514-058f64c6f91c" alt="der21" width="800">