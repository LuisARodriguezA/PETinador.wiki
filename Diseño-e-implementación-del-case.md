## Bases del [Petamentor2](https://petamentor2.com/) en [PETinador](https://github.com/LuisARodriguezA/PETinador)
Como se menciono en [Diseño de la solución](https://github.com/LuisARodriguezA/PETinador/wiki/Dise%C3%B1o-de-la-soluci%C3%B3n/_edit) la base del _case_ para el [PETinador](https://github.com/LuisARodriguezA/PETinador) nace a partir del diseño del [Petamentor2](https://petamentor2.com/) que a su vez esta claramente inspirada por las múltiples propuestas de la comunidad que se han generado a lo largo del tiempo. Estas se dividen en los siguientes subconjuntos

### Base de madera y cortado laser
A esta están fijada todas las partes del [PETinador](https://github.com/LuisARodriguezA/PETinador), en nuestro caso utilizamos una base de madera roble común reciclada, a esta se le agregaron las diferentes partes descritas en este documento. Esta base es importante pues da rigidez y estructura al resto del proyecto, que debido a su escala requiere del uso de elementos pesados como lo son la fuente de poder de 12V al igual que la estructura para el _hotend_.

Asimismo se realizo un modelo 3d para la caja hecha a partir de cortado laser que se realizo en MDF en el servicio de laboratorios ofrecido por la universidad:

![](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/CajaCircuitos.jpg)

Este fue el archivo realizado para el corte:
![](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/Corte%20Laser.jpg)
[Dwg](https://github.com/LuisARodriguezA/PETinador/blob/main/004%20Software/Corte%20Laser%20-%20Petinador1.dwg)

Y finalmente el resultado final:
![Resultado](https://github.com/LuisARodriguezA/PETinador/blob/main/002%20Fotos%20y%20videos%20ELEC/Resultado.jpeg)

### Fuente de alimentación
Para la fuente de alimentación se implemento un motor DC de 12V como se recomienda en las fuentes consultadas para el proyecto, este funciona de manera continua para poder enrollar el PET que va siendo extruido por el sistema, este funciona además a una velocidad constante recomendada por las fuentes consultadas. 

### Bloque o _hotend_
El _hotend_ escogido hace parte de la lista de partes de la impresora Ender 3v2, se vende como repuesto para la misma y fue conectado a un bloque de calor de aluminio estándar para impresoras 3D medianas.

### _Winder_
El sistema para el _winder_ fue tomado directamente del proyecto de [Petamentor2](https://petamentor2.com/), con un mecanismo engranado hecho con impresión 3D. La meta es que en futuras iteraciones este se puedas hacer en el mismo material PET que proporciona la máquina.

### Almacenamiento y alimentador
El sistema de alimentación va de la mano con el _winder_ y es un carrete con una capacidad de 500g de material que esta programado para ser alrededor de 20 botellas de 1.5l de PET.

### Piezas impresas en 3D

![image](https://github.com/LuisARodriguezA/PETinador/assets/147554318/5375ef36-b582-43ca-9d16-bfef20b09df2)
_Foto de las piezas hechas por impresión 3D tales como soportes, engranajes, marcos, etc._

![image](https://github.com/LuisARodriguezA/PETinador/assets/147554318/f19090b3-5dda-4392-a63a-4b875d2c0858)
_Foto de las piezas hechas por impresión 3D de piezas ensambladas_