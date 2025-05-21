**Descripción:**

En esta práctica se exploró el uso de los pines de propósito general (GPIO) de una Raspberry Pi configurados como salidas digitales, mediante la implementación de un contador ascendente de 0 a F en un display de 7 segmentos y el objetivo principal fue familiarizarse con la configuración y operación básica de los pines GPIO, además de demostrar cómo pueden utilizarse para controlar dispositivos externos mediante programación en Python.

Para ello, se definieron al menos siete pines GPIO como salidas digitales, conectando cada uno de ellos a un segmento del display, ademas el contador recorre de forma secuencial los valores hexadecimales del 0 al F, mostrando cada uno durante un segundo antes de pasar al siguiente, lo cual permite observar de forma clara la transición entre los diferentes dígitos.

Como parte de la evidencia de esta actividad, se documentó detalladamente la forma en la que se conectaron los elementos físicos del circuito, así como el código empleado para verificar la funcionalidad de cada uno de los 16 dígitos mostrados en el display.

**Herramientas utilizadas:**

* Raspberry Pi (modelo compatible con GPIO)

* Display de 7 segmentos de ánodo común

* Resistencias de 220Ω

* Cables jumper y protoboard

* Python 3 con biblioteca RPi.GPIO

* Fuente de alimentación (3.3V del GPIO)





