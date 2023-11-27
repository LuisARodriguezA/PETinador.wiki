## Código
[Codigo PETinador](https://github.com/LuisARodriguezA/PETinador/blob/8c4af4d4cf052cd8c6f35a62bd9d934c8a4db28a/004%20Software/Codigo)
## Explicación del codigo
Se importan las bibliotecas necesarias, como machine, dos librerías para el manejo del sensor, y la biblioteca 'time' para controlar los intervalos temporales entre las ejecuciones.

En el código, se define el pin del calentador, en este caso, configurado como el pin veintitrés (23). Además, se establece otro pin, el veintidós (22), para el control del sensor de temperatura. El pin del sensor de temperatura se pasa como argumento a una función requerida por la librería S18x20, específica para ese sensor. Posteriormente, se pasa a un método que escanea esta función, verificando la conexión correcta del dispositivo mediante el número del dispositivo.

Luego se definen dos funciones: una que obtiene la temperatura y la devuelve como un valor numérico, imprimiendo este valor, y otra función llamada 'convertir' que toma la temperatura como parámetro. Si la temperatura está en el rango entre 170 y 180 grados, se activa el PIN correspondiente. Si la temperatura es menor o igual a 175 grados, se mantiene deshabilitado el PIN del calentador para evitar el suministro de energía al sensor del calentador. Este proceso se repite indefinidamente mediante un bucle 'while True', utilizando las dos funciones y la temperatura como argumentos de la función.
