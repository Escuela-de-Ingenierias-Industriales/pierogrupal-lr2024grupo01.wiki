Estudio de un robot móvil: PIERO, características mecánicas y eléctricas, sensores, electrónica de potencia y computacional. ¿Matlab? habrá que ver lo que es si nos han dicho que lo usemos y la forma de aplicarlo. Para este tema se propone la realización la siguiente actividad tipo puzle:
# Piezas del puzle
1. Estudio de las partes del robot PIERO: dispositivos y cableado.
2. Estudio de la programación IDE del Arduino Mega (interrupciones. lectura de encoders).
3. Estudio del Arduino Mega 2560 para su programación con Simulink: librería y entorno específico.
---
## Estudio de la programación IDE del Arduino Mega
Me he dedicado al estudio del Arduino Mega 2560 para su programación con Simulink: librería y entorno específico.
He elaborado un documento word con la morfología del arduino y sus características físicas, luego he buscado librerías útiles para añadir a la hora de programar en Arduino IDE y por último, en el apartado de simulink he puesto enlaces relacionados a vídeos explicatorios de simulink y simulink para robótica y arduino; además he puesto el add-on de matlab que hay que añadir para trabajar con arduino en simulink.
Sobre estas cosas he hecho mis preguntas, que son:
1. Qué paquete añadir en MATLAB para trabajar en simulink para Arduino?
 Simulink Support Package for Arduino Hardware

2. Como configurar y correr el modelo simulink en Arduino
Pasos en Word

3. Algunas librerías para incluir en Arduino ide.
Word

4. Pines de la placa Arduino
Word

5. Características del Arduino 
Word

6. Para que sirven los pines icsp?
Word

7. ¿Como hacer los diagramas de estados en simulink?

8. ¿Como crear modelo en simulink?

Word con la información:
[Arduino 2560 y simulink.docx](https://github.com/user-attachments/files/17075793/Arduino.2560.y.simulink.docx)

---
## Estudio de las partes del robot PIERO: dispositivos y cableado.
Dado que hemos montado un Piero en grupo, esta parte ha sido esencial para la realización del proyecto. A continuación, se detallan los componentes del Piero con sus datasheets correspondientes.

### Motor y encoder

![image](https://github.com/user-attachments/assets/49f3f632-a587-403f-9f5a-f7056f3fdaf0)

Características:
- Tipo: motor reductor de CC
- Modelo: JGA25-371
- Potencia: 3-4W
- Voltaje: 12V
- Actual: 0.25a/0.45a/0.33a
- Velocidad: 18-1930RPM
- Par máximo: 9 kg cm
- Diámetro exterior: 25 mm (diferentes parámetros, diferentes longitudes)
- Rodamiento: 12 mm D, 8 mm de largo
- Velocidad ajustable: Sí

Cableado:
- Cable rojo - alimentación positiva del motor (+) (cambia positivo y negativo del motor, cambia la rotación)
- Cable blanco - alimentación negativa del motor (-) (cambiando positivo y negativo del motor, que cambia la rotación))
- Cable amarillo – retroalimentación de señal (una rotación del motor tiene 11 señales)
- Cable verde – retroalimentación de señal (una rotación del motor tiene 11 señales)
- Cable azul: fuente de alimentación del codificador positivo (+) (3,3-5 V), no puede estar equivocado
- Cable negro - negativo de la fuente de alimentación del codificador (-) (3,3-5 V), no puede estar equivocado


![image](https://github.com/user-attachments/assets/fea4352b-b8fa-4f33-a1c7-63b49241fdc3)

### Sensor ultrasonidos

[Datasheet](https://github.com/user-attachments/files/17090484/GP2Y0A21YK0F.3.PDF)

![image](https://github.com/user-attachments/assets/78fd7a6c-e391-4b4d-b90c-9120e2bf0e58)
![image](https://github.com/user-attachments/assets/2b2d367e-b439-4637-81ec-9d11b6100763)

### Driver de potencia L298

Para adaptar la tensión a una que le sirva a la placa de arduino y que además no queme los demás componentes del Piero es necesario incorporar este driver de potencia.

[Datasheet](https://github.com/user-attachments/files/17090492/L298N-Motor-Driver-Datasheet.1.pdf)

![image](https://github.com/user-attachments/assets/71702b05-3389-4506-8460-dbd443fbd1e3)
![image](https://github.com/user-attachments/assets/4cb752e8-c62c-4c8b-b3fb-e3140763425a)

### Arduino MEGA 2560

Pines de la placa de arduino:
![image](https://github.com/user-attachments/assets/624d45b7-01af-41be-a969-afa861067bd7)
![image](https://github.com/user-attachments/assets/108f2527-ea67-4b91-a194-7f84fff2e115)
![image](https://github.com/user-attachments/assets/c29cbaac-221b-43c5-8f94-435e5430be4e)
Características de Arduino MEGA 2560:
- Microcontrolador: ATmega2560
- Tensión de alimentación: 5V
- Tensión de entrada recomendada: 7-12V
- Límite de entrada: 6-20V
- Pines digitales: 54 (14 con PWM)
- Entradas analógicas: 16
- Corriente máxima por pin: 40 mA
- Corriente máxima para el pin 3.3V: 50 mA
- Memoria flash: 256 KB
- SRAM: 8 KB
- EEPROM: 4 KB
- Velocidad de reloj: 16 MHz
- [Datasheet](https://github.com/user-attachments/files/17090495/atmega2560.2.pdf)


### Interruptor

![image](https://github.com/user-attachments/assets/067e0a7b-9d16-4fdf-8653-8f2584be3a47)

Interruptor de palanca subminiatura Goobay, 2 pines, ON-OFF, carcasa azul
Este interruptor de palanca subminiatura Goobay compacto con 2 pines permite un fácil cambio de ON-OFF y es ideal para proyectos de bricolaje y fabricación de modelos. Con una capacidad de carga máxima de 3A/125V y una robusta palanca metálica, ofrece un rendimiento confiable en un formato pequeño.

Características:
- Dimensiones compactas con un ancho de 5 mm, una altura de 7 mm y una longitud de 8 mm.
- Fácil de usar con funcionalidad ON-OFF, adecuado para una amplia gama de aplicaciones.
- Palanca de metal para una confiabilidad duradera y un control preciso.
- Tipo de interruptor: interruptor de palanca subminiatura
- Número de pines: 2
- Carga máxima: 3A / 125V
- Posiciones del interruptor: ON-OFF
- Montaje: con ojales para soldar
- Color: Azul
- La palanca del interruptor está hecha de metal.
- [Datasheet](https://github.com/user-attachments/files/18267681/Subminiatur.Kippschalter.2.Pin.EIN-AUS-10013.pdf)

### Voltaje sensor

![image](https://github.com/user-attachments/assets/67ecb935-d02a-4e1c-911f-96960a4b468c)

Descripción:
Este módulo se basa en un diseño de principio de divisor resistivo,
Hace que el voltaje de entrada del terminal de interfaz se reduzca 5 veces,
Voltaje de entrada analógico Arduino hasta 5 V, entonces el voltaje de entrada del módulo de detección de voltaje no puede ser superior a 5 V × 5 = 25 V.
(Si se utiliza el sistema de 3,3 V, el voltaje de entrada no puede exceder los 3,3 Vx5 = 16,5 V).
Debido a que los chips Arduino AVR se utilizan en 10 AD, la resolución del módulo analógico es de 0,00489 V (5 V/1023).
Por lo tanto, el módulo de detección de voltaje detecta un voltaje de entrada mínimo de 0,00489 V × 5 = 0,02445 V.

Características:
- Rango de entrada de voltaje: CC 0-25 V.
- Rango de detección de voltaje: DC0.02445V-25V.
- Resolución analógica de voltaje: 0,00489 V.
- Conector de entrada CC: cátodo terminal conectado a VCC, polo negativo GND.
- Interfaz de salida:
- + 5 V o 3,3 V.
- GND
- Clavijas S Arduino AD.

Conexionado:
Pin (-): a masa (GND) del Arduino
Pin (S): a una entrada analógica del Arduino
Pin (+): No se conecta (en caso de conectarlo no tiene efecto).

### Display

Voltímetro autoalimentado modelo (DSN-DVM-368) para indicación sencilla de la tensión continua. Admite tensiones de entre 4,5V y 30V. Se alimenta desde la misma tensión que mide (conexión a 2hilos), por lo que no necesita una conexión específica para ello.

![image](https://github.com/user-attachments/assets/2814ba83-765d-4bc0-bd11-b6bfcc104a2f)

Características:
- Display indicador en color rojo.
- Punto decimal con ajuste automático.
- Dimensiones tremendamente compactas, tan sólo 22x13x8 mm.
- La velocidad de medición es de 200ms aproximadamente.
- Resolución: 1% (+/- 1 dígito).
- Longitud del cable: 150mm aproximadamente.

### LED RGB

![image](https://github.com/user-attachments/assets/e4844373-7cd3-4f00-9c14-da88fd245394)

Está hecho de un enchufe a todo color, por R, G, B El voltaje de entrada PWM de tres pines se puede ajustar en tres colores primarios (rojo/azul/verde) para lograr un efecto de mezcla de color completo. Se puede lograr un módulo de control con efectos de iluminación geniales para Arduino.

Características del producto:
- Uso de LED enchufables a todo color
- Resistencia RGB tricolor limitadora de corriente para evitar quemaduras.
- Se obtiene ajustando PWM tres colores primarios para mezclar diferentes colores.

Parámetros del producto:
- Tamaño: 20x10x7mm (Lx Wx H)
- de PCB Color: negro
- Utiliza LED ultrabrillante a todo color de 5mm
- Con resistencia limitadora de corriente para evitar que se queme el LED
- Se puede conectar a una variedad de microordenadores de un solo chip
- Ilumina el LED a alto nivel
- Voltaje de funcionamiento: 3,3 V/5V
- Peso: 2,2G
- Se puede conectar directamente a la placa base Arduino sin conexión de cable DuPont.
- Basado en el programa de prueba simple Arduino

### Cables Dupont variados

![image](https://github.com/user-attachments/assets/836a7595-7d09-45ca-aa89-6b7d48b47822)

### Portabaterías

![image](https://github.com/user-attachments/assets/0772ab80-220f-4c4d-b97e-fa7bc9be4dee)

### Baterías 18650

![image](https://github.com/user-attachments/assets/430a4054-e221-4c5d-8f23-1ab03e7b9303)

## Estudio de la programación, interrupciones y lecturas de encoders.

Mi parte de la primera tarea consta de encontrar información sobre el encoder y las interrupciones en arduino Mega 2560.

## Datasheet ATmega2560
[atmega2560.pdf](https://github.com/user-attachments/files/17076035/atmega2560.pdf)

---

## Encoder

### 1. ¿Cómo es su pinout?
El encoder que manejamos tiene 6 conexiones, como se aprecia en la siguiente imagen:

![image](https://github.com/user-attachments/assets/f0201dda-52b4-483c-af11-a8c471f1b073)

### 2. ¿Cuál es el funcionamiento del sensor?
El sensor tiene dos sensores de efecto Hall desfasados 90º, lo que permite detectar la dirección de giro. Estos sensores emiten un total de 11 pulsos por vuelta.

### 3. ¿Cómo debe de realizarse la conexión entre el encoder y el Arduino?
Se deben conectar:
- La alimentación del encoder a 3.3V o 5V y GND.
- Las líneas de los sensores de efecto Hall a dos líneas de interrupción externa del Arduino.

---

## Interrupciones en Arduino Mega 2560

### 4. ¿Qué pines de interrupción externa tiene el Arduino?
- Pin 2 : INT4  
- Pin 3 : INT5  
- Pin 18: INT3  
- Pin 19: INT2  
- Pin 20: INT1  
- Pin 21: INT0  

### 5. ¿Cómo se atienden las interrupciones?
Las interrupciones se atienden mediante polling. En la práctica, la biblioteca de Arduino simplifica considerablemente este trabajo.

### 6. ¿Cómo se trabaja con las interrupciones en Arduino IDE?
La programación y el manejo de interrupciones están muy simplificados en Arduino IDE. Ejemplo de código:  

![image](https://github.com/user-attachments/assets/fcf8947d-86bc-4596-9a98-6c14f2fbeafa)

