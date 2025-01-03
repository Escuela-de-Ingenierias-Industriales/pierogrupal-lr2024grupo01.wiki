# Piero 2024/25
**Fecha:** 28/12/2024
**Grupo 1:** Félix Sebastian Romero Koch, Adrián Neira Montesinos, Daniel Vega Moreno

---

## Introducción
Un departamento de robótica ha construido una plataforma móvil denominada PIERO, con tracción diferencial mediante dos motores eléctricos (provistos de sensores de posición del eje), y alimentados a través de un amplificador de potencia gobernado por una tarjeta tipo Arduino Mega 2540. Nos pide que como ingenieros estudiemos la plataforma y desarrollemos todo lo necesario para que pueda ser controlada con consignas de velocidad lineal y angular. Habría pues que realizar una caracterización mecánica y eléctrica del vehículo y desarrollar el software necesario para que se ejecute en el Arduino. Como ayuda el departamento nos ha suministrado la herramienta software Matlab y nos asegura su idoneidad para la creación de este software de control. 
<div align="center">
<img src="https://github.com/user-attachments/assets/08a63749-983f-4595-aede-a117a6fc38f7">
</div>

---

## Objetivos
Los objetivos que se buscan cumplir con este proyecto son los siguientes:
1. Estudio de la plataforma robótica móvil PIERO, I/O y navegación reactiva básica en Simulink sobre arduino.
2. Lectura de los codificadores, y las funciones de programación de bajo nivel en Simulink (sfunction)
3. Identificación y simulación de los sistemas motor, comunicaciones serie y generador de señales en Simulink
4. Ajuste de los controladores de velocidad de PIERO.
5. Modelado cinemático, con control de orientación .
6. Control de trayectorias con señales de relés y diagramas de estados. 
7. Seguimiento de trayectorias con persecución pura y programación con mfunction.
8. Seguimiento de trayectorias de aceleración limitada con evitación de obstáculos.

---

## Estructura del Proyecto
A continuación, se detalla cómo se organizará el proyecto en términos de archivos, carpetas y herramientas utilizadas.

- **Repositorio:** Contendrá todo el código fuente y archivos relacionados.
- **Wiki:** Actuará como la documentación oficial del proyecto explicando cada avance y logro conseguido.