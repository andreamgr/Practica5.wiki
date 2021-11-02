# Práctica 5 - ADC y PWM
 
## Descripción
El estudiante implementará un sistema basado en microcontrolador y desarrollado con el compilador XC8. El sistema tomará una lectura de un potenciómetro conectado en una de las entradas de ADC y lo usará para controlar la salida de un PWM conectado a un led.
 
## Objetivo
Hacer uso de los registros de configuración del ADC y PWM. 20 puntos extras si las tareas son atendidas a través de una interrupción a partir del ADC.

## Material
* Protoboard
![](https://github.com/andreamgr/Practica5/blob/main/protoboard.jpg)
* PIC18F4550
![](https://github.com/andreamgr/Practica5/blob/main/PIC18.jpg)
* Potenciómetro
![](https://github.com/andreamgr/Practica5/blob/main/potenciometro.jpg)
* LCD 16x4
![](https://github.com/andreamgr/Practica5/blob/main/lcd.jpg)
* Led
![](https://github.com/andreamgr/Practica5/blob/main/leds.jpg)

## Desarrollo
La práctica deberá funcionar de la siguiente manera: a. Al girar la perilla del potenciómetro, se modificará el potencial que entrega a la terminal del ADC del PIC.
b.El potencial es convertido en un código de 0 a 1023. El valor que se ha tomado del potenciómetro, mostrado en el LCD.
c.El código se emplea para controlar el ciclo de trabajo de una salida PWM a 10KHz, en la que se conecta un led.
Para poder realizar esto hicimos uso de una hoja de excel que nos facilita los cálculos
![image](https://user-images.githubusercontent.com/88679162/139723272-4f685ea2-a2c7-41f6-b8de-2ca6f99c5196.png)

d.Se debe de observar como la intensidad del led varía de acuerdo al ciclo de trabajo de la señal PWM.
Para ello se debe hace uso de la modulacion del ciclo de trabajo del CCP2 module con esta formula:

![image](https://user-images.githubusercontent.com/88679162/139723450-70d7411e-5efc-4d1f-b70f-ed9c20851029.png)

Para finalmente cargar el siguiente valor, considerando un reloj de 20Mhz: 125
Y esto con la lectura del ADC y su rutina de interrupción nos permite variar la intensidad de nuestro led.

**SIMULACIÓN EN PROTEUS**
![](https://github.com/andreamgr/Practica5/blob/main/proteus.jpeg)
 
## Preguntas y resultados
1.¿Cuál timer da servicio al PWM y cúal al ADC? El Timer 0 en ambos 


2.¿Cómo se da servicio de interrupción al PWM y al ADC?

![](https://github.com/andreamgr/Practica5/blob/main/servicio.jpeg)


3.Describa las ventajas y desventajas de atender al PWM y al ADC dentro del programa principal o una subrutina, en vez de un servicio de interrupción
Una desventaja es que si esta dentro del programa principal nunca termina (continua), en cambio si esta en un servicio de interrupción podemos proporcionarle una pausa definida.

## Video Final
En el siguiente video se muestra la demostración de forma física:
**https://youtu.be/CP7rhqAdDIE**
