Para hacer una toma de contacto con el Piero antes de comenzar con un control más serio del robot se ha elaborado un modelo en simulink con las siguientes características:

- Modelo de señalización con leds, y  aplicación a la batería: (entrada num 1_15 codificando intermitencia+RGB) (Umbrales bateria-> azul> 11.2>rojo> 11> rojo parpadeante) 

- Modelo  de movimiento de motores: (entrada num [+-255izq, +-255dcha]) hay que indicar dirección adelante/atras y rueda izqd/dcha

- Modelo de sensores de distancia: (salida num [distancia izq, distancia dcha] en cm (más adelante completar con el sensor de voltaje)

---

## Modelo

El modelo elaborado es el mostrado en la imagen:

<img src="https://github.com/user-attachments/assets/0f5ea03a-8a2e-4bfe-a03c-ba2fda82b377" alt="Modelo esquiva obstaculos" width="600">

## Subsistemas
### Sensores

A este subsistema le entra la salida de los sensores que entran por los pines A1 y A2. Se encarga de transformar el valor en tensión a distancia en centímetros. Para ello en el datasheet del sensor hay una gráfica mostrada en el apartado [Sensor ultrasonidos](Estudio%20del%20Piero%20y%20de%20sus%20componentes#Sensor-ultrasonidos) que relaciona ambas variables y de la que se pueden sacar los suficientes puntos para adaptar la ganancia que se ve en la imagen.

<img src="https://github.com/user-attachments/assets/89eacede-1f40-4f03-b67a-b836cb70c30a" alt="Subsistema sensores" width="600">

### Control de Leds

El control de leds tiene como entrada las salidas de los sensores en centímetros y como salida 4 bits que representan las 4 opciones de obstáculos (no hay obstáculo, obstáculo derecha, obstáculo izquierda y obstáculo en ambos lados). La entrada se compara con un valor en centímetros (en este caso 20) y si se iguala o supera el valor no hay obstáculo en ese lado y si es menor sí hay obstáculo. El resto de la lógica está para proporcionar los cuatro bits de salida que representan las opciones de obstáculos.

<img src="https://github.com/user-attachments/assets/cc5634ad-37b9-4088-884e-ce456f1679dc" alt="Subsistema control de Leds" width="600">

### Leds

Este subsistema recibe los cuatro bits que indican donde se encuentran los obstáculos y dependiendo de la situación enciende el Led de un color u otro. Se enciende de verde si no hay obstáculos, de azul si hay obstáculo a la izquierda, de rojo si hay obstáculo a la derecha y rojo parpadeante si hay obstáculos a ambos lados.

<img src="https://github.com/user-attachments/assets/aecaf310-a58b-4775-aea7-32570456cd2c" alt="Subsistema Leds" width="600">

### Control de motores

El control de motores también recibe los bits de los obstáculos y según donde haya obstáculo recibe un valor fijo de velocidad u otro. Si no hay obstáculos, ambas ruedas reciben 80 de PWM y sigue recto, si hay obstáculo a la derecha gira a la izquierda, si hay obstáculo a la izquierda gira a la derecha y si hay obstáculos a ambos lados se mueve hacia atrás girando hacia la derecha.

<img src="https://github.com/user-attachments/assets/146b7047-d131-4e86-a9f9-37a17fddfe31" alt="Subsistema Control de motores" width="600">

### Motores

Los motores reciben las velocidades en PWM del bloque control de motores y se las mandan a las respectivas ruedas. La rueda derecha está conectada a los pines 8, 9, 10 y la izquierda a los pines 11, 12 y 13.

<img src="https://github.com/user-attachments/assets/c8aee4e4-964f-465e-815c-0e6437abd732" alt="Subsistema Motores" width="600">

# Vídeo de funcionamiento

https://github.com/user-attachments/assets/bbd9c0fc-73d4-448a-9d93-cf2f88986711

