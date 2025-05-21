**Descripción:**

En esta práctica se exploró el uso de los pines de propósito general (GPIO) de una Raspberry Pi configurados como salidas digitales, mediante la implementación de un contador ascendente de 0 a F en un display de 7 segmentos y el objetivo principal fue familiarizarse con la configuración y operación básica de los pines GPIO, además de demostrar cómo pueden utilizarse para controlar dispositivos externos mediante programación en Python.

Para ello, se definieron al menos siete pines GPIO como salidas digitales, conectando cada uno de ellos a un segmento del display, ademas el contador recorre de forma secuencial los valores hexadecimales del 0 al F, mostrando cada uno durante un segundo antes de pasar al siguiente, lo cual permite observar de forma clara la transición entre los diferentes dígitos.

Como parte de la evidencia de esta actividad, se documentó detalladamente la forma en la que se conectaron los elementos físicos del circuito, así como el código empleado para verificar la funcionalidad de cada uno de los 16 dígitos mostrados en el display.

**Herramientas utilizadas:**

* Raspberry Pi 

* Display de 7 segmentos de ánodo común

* Resistencias de 220Ω

* Cables jumper y protoboard

* Python 3 con biblioteca RPi.GPIO

* Fuente de alimentación (3.3V del GPIO)

**Metodología**

## Para llevar a cabo la práctica, se diseñó un sistema básico de control digital mediante los pines GPIO de la Raspberry Pi, el procedimiento seguido fue el siguiente:

1. Asignación de pines: Se definieron siete pines GPIO como salidas digitales, cada uno de ellos conectado directamente a un segmento del display de  segmentos (A a G).

2. Codificación hexadecimal: Se creó un diccionario en Python que contiene la codificación binaria correspondiente a cada uno de los 16 dígitos hexadecimales (del 0 al 9 y de la A a la F), donde cada valor define el estado (encendido o apagado) de los siete segmentos.

3. Secuencia de visualización: Se implementó un ciclo while que recorre todos los valores del diccionario, mostrando cada uno en el display durante un segundo. Esto se logra utilizando la función time.sleep(1) para generar el retardo.

4. Lógica de control: Debido a que el display utilizado es de ánodo común, se aplicó una lógica invertida en la salida de los pines: un nivel bajo (LOW) activa el segmento (lo enciende) y un nivel alto (HIGH) lo desactiva (lo apaga).

5. Entradas: No se utilizaron entradas en esta práctica, ya que el contador es completamente automático y no depende de eventos externos.

6. Salidas: Los pines GPIO envían señales digitales a los segmentos del display, determinando cuáles deben encenderse en cada momento.

## Por otro lado, nuestras condiciones de operación, fueron:

* Voltaje máximo por pin: 3.3 V (valor nominal de salida de los GPIO de la Raspberry Pi).

* Lógica invertida: Aplicada para operar correctamente con el display de ánodo común.

*  Tiempo de actualización: Cada dígito se muestra durante un segundo antes de pasar al siguiente, lo que permite una transición clara y visualmente comprensible entre los valores.





