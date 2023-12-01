## Imagenes sobre los diseños creados sobre las tecnologías a usar
### Circuito
El diseño se divide fundamentalmente en dos partes principales: el sensor de temperatura y el calentador. En un momento dado, nos enfrentamos a la necesidad de adquirir un transistor, específicamente uno de tipo PNP en lugar de NPN, lo cual resolvimos incorporando otro transistor (NPN) para facilitar el cambio, garantizando que recibiera cero voltios en la entrada cada vez que enviábamos una señal a través de uno de los pines del Esp32. Esta info viene de la gran colaboración que nos proporciono el profe Jhonny para el planteamiento base del esquemático:

![circuito1](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/CircuitoProfe1.jpeg)
![circuito1](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/CircuitoProfe2.jpeg)


Cuando se emite una señal por el pin, el transistor NPN se activa al recibir tres voltios en la base. Esta activación cierra el circuito que conduce a GND, reduciendo así los voltios en la base del primer transistor a cero, lo que provoca su activación. Este proceso genera calor en la entrada y, por ende, en el calentador.

En caso de desactivarse la base del primer transistor, se permitiría que doce voltios fluyeran hacia la base del segundo transistor, evitando la activación del calentador. El control de la activación de este pin, se logra a través de una lectura resistiva de un sensor Pt100 de temperatura. Por lo cual, al realizar diversos cálculos se llega a una cantidad de resistencia equivalente a la temperatura deseada para poder condicionar la salida de voltaje del ESP32.

[Archivo de Qucs](https://github.com/LuisARodriguezA/PETinador/blob/main/004%20Software/Simulation.sch)

![Simulación Circuito Qucs Transistores](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/imagen.png)

Adicionalmente, el circuito incluye un conector Jack para suministrar los doce voltios necesarios. Asimismo, se integra un regulador de voltaje (A.M.S. 1117) que, conectado a G.N.D., convierte los doce voltios de entrada en cinco voltios de salida, destinados a alimentar el ESP32. Por último, se incorpora un capacitor que, según la explicación del profesor, se conecta al ESP32 y al G.N.D., brindando mayor estabilidad al sistema.

![134c49cd-e7a9-4927-988e-b3919dfac40e](https://github.com/LuisARodriguezA/PETinador/assets/147554318/11168d5e-fab3-452f-8c96-3dff18acab60)
_Foto del circuito general del PETinador_

## Diseño de PCB en KiCad
[Circuito pdf](https://github.com/LuisARodriguezA/PETinador/blob/main/003%20Hardware/circuit_pdf.pdf)
![daa8461f-38b8-4e06-9164-b40a8fbf9f47](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/CircuitoPCB.jpeg)
_Esquema del circuito del PETinador_

![d3a70428-135a-4d30-a6f1-a2d42a1c8344](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/PCB%20Footprint.png)

_Foto del diseño de la PCB del PETinador_

![1bf01c05-0b20-40c8-b9ba-401d05101097](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/3dview.png)
_Diseño final de la PCB en 3D_

## Implementación PCB

![](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/Pcb1.jpeg)
![](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/Pcb2.jpeg)

_Imagen de la PCB con componentes soldados_
![WhatsApp Image 2023-12-01 at 10 51 53](https://github.com/LuisARodriguezA/PETinador/assets/144032031/77651ef0-f591-4a7b-979c-877da9fe8aaa)
![WhatsApp Image 2023-12-01 at 10 52 32](https://github.com/LuisARodriguezA/PETinador/assets/144032031/97e9293d-2f20-42d6-ab02-6d0296b69c21)
_Imagen de la PCB con los sensores, actuadores y demás componentes interconectados_
![WhatsApp Image 2023-12-01 at 10 49 38](https://github.com/LuisARodriguezA/PETinador/assets/144032031/c6ac8b91-6457-49f9-a818-4b74bff642be)
