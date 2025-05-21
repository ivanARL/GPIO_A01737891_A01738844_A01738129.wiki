## **Descripción:**

En esta práctica se exploró el uso de los pines de propósito general (GPIO) de una Raspberry Pi configurados como salidas digitales, mediante la implementación de un contador ascendente de 0 a F en un display de 7 segmentos y el objetivo principal fue familiarizarse con la configuración y operación básica de los pines GPIO, además de demostrar cómo pueden utilizarse para controlar dispositivos externos mediante programación en Python.

Para ello, se definieron al menos siete pines GPIO como salidas digitales, conectando cada uno de ellos a un segmento del display, ademas el contador recorre de forma secuencial los valores hexadecimales del 0 al F, mostrando cada uno durante un segundo antes de pasar al siguiente, lo cual permite observar de forma clara la transición entre los diferentes dígitos.

Como parte de la evidencia de esta actividad, se documentó detalladamente la forma en la que se conectaron los elementos físicos del circuito, así como el código empleado para verificar la funcionalidad de cada uno de los 16 dígitos mostrados en el display.

## **Herramientas utilizadas:**

* Raspberry Pi 

* Display de 7 segmentos de ánodo común

* Resistencias de 220Ω

* Cables jumper y protoboard

* Python 3 con biblioteca RPi.GPIO

* Fuente de alimentación (3.3V del GPIO)

## **Metodología:**

**Para llevar a cabo la práctica, se diseñó un sistema básico de control digital mediante los pines GPIO de la Raspberry Pi, el procedimiento seguido fue el siguiente:**

1. Asignación de pines: Se definieron siete pines GPIO como salidas digitales, cada uno de ellos conectado directamente a un segmento del display de  segmentos (A a G).

2. Codificación hexadecimal: Se creó un diccionario en Python que contiene la codificación binaria correspondiente a cada uno de los 16 dígitos hexadecimales (del 0 al 9 y de la A a la F), donde cada valor define el estado (encendido o apagado) de los siete segmentos.

3. Secuencia de visualización: Se implementó un ciclo while que recorre todos los valores del diccionario, mostrando cada uno en el display durante un segundo. Esto se logra utilizando la función time.sleep(1) para generar el retardo.

4. Lógica de control: Debido a que el display utilizado es de ánodo común, se aplicó una lógica invertida en la salida de los pines: un nivel bajo (LOW) activa el segmento (lo enciende) y un nivel alto (HIGH) lo desactiva (lo apaga).

5. Entradas: No se utilizaron entradas en esta práctica, ya que el contador es completamente automático y no depende de eventos externos.

6. Salidas: Los pines GPIO envían señales digitales a los segmentos del display, determinando cuáles deben encenderse en cada momento.


**Por otro lado, nuestras condiciones de operación, fueron:**

* Voltaje máximo por pin: 3.3 V (valor nominal de salida de los GPIO de la Raspberry Pi).

* Lógica invertida: Aplicada para operar correctamente con el display de ánodo común.

*  Tiempo de actualización: Cada dígito se muestra durante un segundo antes de pasar al siguiente, lo que permite una transición clara y visualmente comprensible entre los valores.

## Análisis del código:
```python
import RPi.GPIO as GPIO
import time
```

Se importan las bibliotecas necesarias. RPi.GPIO permite controlar los pines GPIO desde Python, mientras que time se utiliza para manejar retardos en la visualización.

***

```python
GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)
```

Se configura la numeración de pines en modo BCM, que hace referencia al número del pin según el procesador (y no al número físico de la placa). También se desactiva la advertencia de configuración repetida de pines.
***
```python
pines = {'A': 17, 'B': 18, 'C': 27, 'D': 22, 'E': 23, 'F': 24, 'G': 25}
```

Se define un diccionario que asocia cada segmento del display con un pin GPIO específico. Estos pines serán utilizados como salidas digitales para controlar cada LED del display.

***

```python
for pin in pines.values():
	GPIO.setup(pin, GPIO.OUT)
	GPIO.output(pin, GPIO.HIGH)
```

***

Cada pin definido es configurado como salida (GPIO.OUT) y se inicializa en estado alto (HIGH), lo cual corresponde a apagado en un display de ánodo común, donde el estado bajo (LOW) enciende el segmento.

```python
hex_seg = {
    '0': [1,1,1,1,1,1,0],
    '1': [0,1,1,0,0,0,0],
    '2': [1,1,0,1,1,0,1],
    '3': [1,1,1,1,0,0,1],
    '4': [0,1,1,0,0,1,1],
    '5': [1,0,1,1,0,1,1],
    '6': [1,0,1,1,1,1,1],
    '7': [1,1,1,0,0,0,0],
    '8': [1,1,1,1,1,1,1],
    '9': [1,1,1,1,0,1,1],
    'A': [1,1,1,0,1,1,1],
    'B': [0,0,1,1,1,1,1],
    'C': [1,0,0,1,1,1,0],
    'D': [0,1,1,1,1,0,1],
    'E': [1,0,0,1,1,1,1],
    'F': [1,0,0,0,1,1,1]
}
```
Se crea un diccionario que contiene la representación binaria de cada dígito hexadecimal, cada valor es una lista de siete bits que indica qué segmentos deben encenderse (1) o apagarse (0) para mostrar el dígito correspondiente

***
```python
def mostrar_digito(digito):
	print("Mostrando:", digito)
	pattern = hex_seg[digito]
	for i, seg in enumerate(['A', 'B', 'C', 'D', 'E', 'F', 'G']):
    	GPIO.output(pines[seg], GPIO.LOW if pattern[i] else GPIO.HIGH)
	time.sleep(1)
```

Esta función toma un carácter como argumento (por ejemplo, '5' o 'B') y activa los segmentos necesarios para representarlo pero al ser un display de anodo comun se invierte la lógica, un 1 en el patrón se convierte en LOW para encender el segmento, al final, se espera un segundo para mantener el dígito visible antes de cambiar al siguiente.
***

```python
def main():
    try:
        while True:
            for digito in hex_seg:
                mostrar_digito(digito)
```
La función main() inicia un ciclo infinito que recorre todos los valores del diccionario hex_seg, mostrando uno por uno de forma continua

***
```python
	except KeyboardInterrupt:
    	print("Programa interrumpido por el usuario.")
	finally:
    	for pin in pines.values():
        	GPIO.output(pin, GPIO.HIGH)
    	GPIO.cleanup()
    	print("GPIO limpiado. Programa finalizado.")
```
Si el usuario interrumpe el programa (por ejemplo, con Ctrl + C), se muestra un mensaje y se asegura que todos los segmentos queden apagados. Finalmente, se libera la configuración de los pines GPIO con GPIO.cleanup(), una buena práctica para evitar conflictos futuros.

***
```python
if __name__ == "__main__":
	main()
```
Este fragmento asegura que la función main() solo se ejecute cuando el archivo se ejecuta directamente, no cuando es importado como módulo. Se corrigió correctamente la sintaxis con __name__ y __main__.

## Resultados:
**Resultado esperado:**

Al ejecutar el programa, se espera que el display de 7 segmentos muestre de manera secuencial todos los dígitos en notación hexadecimal, del 0 al F. Cada carácter debe permanecer visible durante un segundo antes de pasar al siguiente. Este comportamiento confirma la correcta configuración de los pines GPIO como salidas digitales, la activación adecuada de los segmentos mediante lógica invertida (por tratarse de un display de ánodo común), y la correcta implementación del retardo temporal entre dígitos.

**Resultado obtenido:**

Durante la ejecución del programa, el display de 7 segmentos mostró correctamente los dígitos del 0 al F en secuencia, con una duración aproximada de un segundo entre cada transición. Cada segmento se iluminó de forma adecuada de acuerdo con la codificación definida, y no se observaron errores en la visualización ni en el comportamiento de los pines GPIO, esto evidencia que la conexión física entre la Raspberry Pi y el display fue exitosa, y que el código implementado funcionó conforme a lo esperado.

**Errores detectados y calibración:**

Durante el desarrollo de la práctica, no se detectaron errores de conexión ni problemas en la codificación de los segmentos del display, se confirmó el uso adecuado de resistencias de 220Ω en cada segmento, lo cual es fundamental para proteger el display de posibles sobrecorrientes,además, fue necesario corregir un error de sintaxis en la línea if __name__ == "__main__" del código, ya que una escritura incorrecta impedía la ejecución del programa, esta corrección permitió que el script funcionara correctamente y que el contador se ejecutara sin interrupciones.

[link de video demostrativo:](https://youtube.com/shorts/2P-oFQCVSfc?feature=shared)

## Conclusión:
El control de salidas digitales mediante los pines GPIO de la Raspberry Pi resulta ser un proceso directo y eficaz, especialmente en aplicaciones como el manejo de un display de 7 segmentos. Esta práctica permitió comprobar la importancia de considerar el tipo de display utilizado (ánodo o cátodo común), ya que de ello depende la lógica de activación de los segmentos, asimismo, se destacó la necesidad de validar correctamente las conexiones eléctricas y emplear resistencias limitadoras para evitar daños a los componentes electrónicos. 


