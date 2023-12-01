## Código
## Explicación del codigo
Se importan las librerías correspondientes para el manejo de los pines y los intervalos de tiempo. Se definen los pines a utilizar y cada uno de los puertos de ADC estipulados.
```
import machine, time
from machine import ADC
pin_heater = machine.Pin(4, machine.Pin.OUT)
led = machine.Pin(35, machine.Pin.IN)
inp = ADC(led)

```
- Temp(_): Donde se establece toda la lógica para hallar el valor de la resistencia dentro del PT100, este valor se halla a través de un puerto ADC conectado al esp32, el cúal retorna el valor en 16 bits del voltaje que registra. Este valor es convertido a voltios a través de una regla de tres.
El valor es restado con 3v3, para hallar el voltaje que sobra dentro del circuito. Se halla la intensidad del circuito a través del paso anterior y teniendo en cuenta la resistencia que se colocó en el divisor de voltaje del circuito(500). Con este valor, se puede hallar la resistencia del Pt100, dividiendo el voltaje leído del ADC dividido entre la intensidad anterior. Por ultimo se toma un promedio de 1000 datos debido al ruido dentro del circuito.

```
def temp():
    total = 0 
    count = 0
    while count < 1000:
        adc = inp.read_u16()
        adc_to_v = (3.3*adc)/65535
        paso1 = 3.3 - adc_to_v
        paso2 = paso1/500
        if paso2 != 0:
            paso3 = adc_to_v/paso2
        total += paso3
        count += 1
    print(total/count)
    return total/count
```
- conv(tem): En este caso, esta función toma como argumento tem que es la resistividad del Pt100 el cúal es retornado por temp(). En este caso, esta función solo se encarga de confirmar el estado de la resistencia. Si es menor a los 73, enciende el heater, caso contrario, apaga el pin para poder controlar la temperatura dentro de ese rango.
```
def conv(tem):
    if tem < 73:
        pin_heater.on()
    elif tem >= 83:
        pin_heater.off()
```
Por ultimo es llamada la función dentro de un bucle while que llama a ambas funciones para poder ejecutarse durante todo momento en el que se inicialice el circuito.
``` 
while True:
    conv(temp())
```  
## Diagrama de Flujo
![Diagrama de Flujo](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/Diagrama%20de%20Flujo(3).png)
