# Introducción

En este modelo se usará el modelo de PurePursuit realizado en el apartado anterior para intentar conseguir que este sea capaz de realizar una trayectoria dada, aunque, se disponga de obstáculos en el camino. Para ello, se usará el [Modelo PurePursuit Simulink](Trayectorias-Pure-Pursuit#modelo-purepursuit-simulink).

# Esquema

El esquema empleado será el siguiente:

![image](https://github.com/user-attachments/assets/5ecfdcd7-4ed3-4587-b98a-037fb348bf0f)

Como se puede ver el esquema es muy similar al usado en el PurePursuit, salvo que se le añadirá a este un bloque que actuará cuando se detecte un obstáculo por los sensores, enviando una señal de control para que solo se lean las velocidades enviadas por este bloque cuando se detecten obstáculos.
 
## Bloque Diagrama de Estados

![image](https://github.com/user-attachments/assets/904e0574-a152-4207-b587-07a138c8dab0)

Como se puede ver este bloque tendrá como entradas la pose y las medidas de los [sensores](Piero-esquiva-obstáculos#sensores) y tendrá como salidas las velocidades lineal y angular, además de la señal de control previamente comentada.

El diagrama de estados de este bloque es el siguiente:

![image](https://github.com/user-attachments/assets/e9c44604-33d7-4f02-afc9-b40bbb540604)

Como se puede ver el bloque consta de 4 estados, en los que se distinguen la ausencia de obstáculos, la presencia de obstáculos por la derecha, por la izquierda y en ambos lados.

### Funcionamiento

Cuando no se detectan obstáculos no se enviará velocidad ninguna, ya que, la señal de control estará apagada y, por tanto, no intervendrá ninguna velocidad de este bloque.

Cuando se detecten obstáculos tanto por derecha, como por izquierda se activará la señal de control y se enviará una velocidad angular que consiga cambiar la dirección del PIER2D2 durante 1 segundo.

Cuando se detecten obstáculos por ambos lados el PIER2D2 cambiará su dirección al igual que el caso anterior, pero lo hará durante 2 segundos, intentando así que le giro supere los 90º 


# Resultado

Este modelo no se podrá simular en la herramienta, ya que no se detectará presencia de obstáculos y tendrá como resultado el mismo que en el (Modelo PurePursuit Simulink)[Trayectorias-Pure-Pursuit#resultados].

En cuanto al resultado en el PIER2D2 se obtuvo el siguiente resultado:

https://github.com/user-attachments/assets/45b2af8b-2bc0-4de7-ac89-043083c990c7

Donde se puede ver como consigue realizar correctamente la trayectoria evitando los obstáculos en este, en algunos momentos parece que esquiva obstáculos sin que estos existan, estos se debe a los propios sensores de infrarrojos usados, que cuentan con un error importante, además de la distancia de medición usada en los sensores que era muy alta para la trayectoria usada, al pasar esta muy cerca de una pared
