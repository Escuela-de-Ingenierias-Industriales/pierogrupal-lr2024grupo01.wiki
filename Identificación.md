# Introducción.
Este apartado trata de obtener la función de transferencia de nuestro sistema de motores real, para ello recogeremos la información de salida del sistema, en respuesta a una señal de entrada conocida. Empleando la herramienta de Matlab identificación de sistemas estimaremos una función de transferencia para tener un modelo de nuestro sistema de motores con el que simular y sintonizar nuestros controladores.

# Proceso.
## Modelo empleado.
Este es el modelo que emplearemos para generar la señal de entrada y recoger la información de salida.

<img src="https://github.com/user-attachments/assets/afb8eaf7-332d-4037-a49d-f171987a8990" alt="Modelo motores " width="800">

## Generación de señal de estímulos.
El primer paso para generar el modelo de nuestros motores es obtener la respuesta de nuestro sistema real a una señal conocida. Para ello se estimularán nuestros motores con una señal de entrada de escalones. La generamos en Matlab a través del siguiente escenario:

<img src="https://github.com/user-attachments/assets/be391b7f-3c7a-4bb9-a2b9-e313422dd24c" alt="Escenario pulso" width="800">

## Almacenamiento de la señal de salida.
La respuesta a la señal de salida se almacena en el workspace de Matlab. Este workspace lo salvamos en "Data" para posteriormente trabajar con las herramientas pertinentes.

## Herramienta de identificación de sistemas.
Esta es la interfaz de la herramienta con la cual generaremos un modelo de nuestros motores.

<img src="https://github.com/user-attachments/assets/7408eedc-3d41-4094-8498-7539dc6839b9" alt="herramienta identificacion" width="600">

Importaremos los datos obtenidos anteriormente y preprocesaremos los datos para solo emplear tramos significativos en la generación del modelo. Hay que tener en cuenta que se realiza tanto para el motor izquierdo como para la derecho.

<img src="https://github.com/user-attachments/assets/ec5ca8b6-ea08-4b17-a690-51ba972e51d5" alt="Preproc" width="600">

Una vez tenemos los datos importados correctamente, estimamos funciones de transferencia para cada uno de los motores. Estimaremos funciones de transferencia de un polo, de dos polos y de un cero y dos polos.

### Visualización de datos.
<img src="https://github.com/user-attachments/assets/a19170c9-c48c-455e-a651-50075d85b7dc" alt="1polo izq" width="600">

### Función de un polo.
<img src="https://github.com/user-attachments/assets/de964111-56b9-4fc7-a75e-4cfe5755c7f2" alt="1polo izq" width="600">
<img src="https://github.com/user-attachments/assets/e1fb2eb4-ecdc-40fd-9f26-798c5abf52fc" alt="1polo der" width="600">

### Función de dos polos.
<img src="https://github.com/user-attachments/assets/fc8c67b2-1ea6-4046-8c28-011fe7a66db7" alt="izq20" width="600">
<img src="https://github.com/user-attachments/assets/bd438278-ca52-474d-a9d3-c5ae4c51f96a" alt="der20" width="600">

### Función de dos polos y un cero.
<img src="https://github.com/user-attachments/assets/99d246ec-1ee9-458a-9082-6a6a64efe9ce" alt="izq21" width="600">
<img src="https://github.com/user-attachments/assets/4c0db41c-9100-4fb4-a55b-45442d7ecfd3" alt="der21" width="600">

### Elección del modelo.

Para elegir el modelo tenemos que llegar a un compromiso entre complejidad y lo buena que es la estimación. En este caso se seleccionarán las funciones con dos polos y ningún cero. Con estas funciones de transferencia crearemos el modelo de los motores en Simulink que emplearemos para simular y sintonizar los controladores. Finalmente generamos el siguiente subsistema, "PieroModel".

<img src="https://github.com/user-attachments/assets/f0156cfd-ed8e-44fc-bdd0-be05a564e4b6" alt="der21" width="800">