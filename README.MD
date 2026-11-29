## Código GitHub
https://github.com/albarastillero/mi-gta

## Resumen
En esta práctica sobre GTA tratamos de crear una aplicación web en el que se introducen un nombre, un personaje y una dificultad de misión (index.php); luego, se muestra por pantalla los resultados de las misiones, con un resumen al final.

En cuanto al código, primero index.php contiene el formulario sobre el cual se introducen los datos al principio, de este formulario mediante el método de HTTP post la información pasa al archivo procesar, en el cual se pasa la información obtenida a variables de php. 

A continuación, dentro de la carpeta de includes están config.php y datos.php, el primero contiene constantes, y el segundo, dos arrays, uno con las misiones y el otro con los personajes disponibles. También en esta carpeta están el header y el footer que se incluye al resto de archivos, además está funciones.php que contiene las funciones usadas posteriormente en el código.

Por último, en resultados.php se muestra la última página de la aplicación web.

## Problemas encontrados
Solo he tenido un problema sin contar la creación de las mejoras, en la mejora de obtener la misión más cara tuve un fallo de sintaxis ya que me faltaba un ; y estuve bastante tiempo hasta encontrar el error.

## Mejoras realizadas
He realizado las cinco mejoras propuestas.

Primero la función de generar estrellas según la dificultad, me he basado en el código que se nos otorga en el apartado en el paso 8 y lo he transformado a una función.

Luego, añadir un nuevo personaje al array de datos.

Después, crear la función para obtener la misión más cara, que básicamente funciona como un comparador de ir avanzando en el array y viendo cual es la más cara.

Posteriormente, añadir un comentario al formulario en index y mostrarlo en los resultados.

Para finalizar, ordenar con usort, el cual me ha parecido el más complicado debido a tener que usar una nueva función, y entender su lógica.

## Conclusiones personales
Me ha parecido una práctica bastante entretenida y útil para ver mis mayores dificultades y defectos en php, haciendo así que me pueda preparar mejor para los examenes . 
