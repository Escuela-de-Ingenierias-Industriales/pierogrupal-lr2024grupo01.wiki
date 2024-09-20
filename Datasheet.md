**Información relevante arduino**
![image](https://github.com/user-attachments/assets/624d45b7-01af-41be-a969-afa861067bd7)
![image](https://github.com/user-attachments/assets/108f2527-ea67-4b91-a194-7f84fff2e115)
![image](https://github.com/user-attachments/assets/c29cbaac-221b-43c5-8f94-435e5430be4e)
Características de Arduino MEGA 2560
•	Microcontrolador: ATmega2560
•	Tensión de alimentación: 5V
•	Tensión de entrada recomendada: 7-12V
•	Límite de entrada: 6-20V
•	Pines digitales: 54 (14 con PWM)
•	Entradas analógicas: 16
•	Corriente máxima por pin: 40 mA
•	Corriente máxima para el pin 3.3V: 50 mA
•	Memoria flash: 256 KB
•	SRAM: 8 KB
•	EEPROM: 4 KB
•	Velocidad de reloj: 16 MHz

Alimentar con pilas por el pin Vin. Si queremos usar el pin 5V, tienen que entrar 5V no más.
Sensor de batería a entrada analógica, láseres a entrada i2c (scl, sda, d21, d20), LED a ??
Motores: actuación(línea digital, PWM: D0-D13, 2 por motor como mucho), para sensorizar(encoder) pines D18-D21 y D2 y D3. Alimentación motor: 2 cables 12V, Alimentación encoders: 2 cables 5V, encoders(efecto hall): otros 2 cables.
NO PONER PWM AL ENABLE DEL DRIVER DE POTENCIA. USAR LA DIRECCIÓN.
digitalRead en Arduino IDE MUY INEFICIENTE, UTILIZAR INTERRUPCIONES.