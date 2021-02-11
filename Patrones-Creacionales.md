Los patrones de **creación** tiene como finalidad la creación de objetos y dichos  independientes de las clases abstractas.

> 1. Nombre; Abstract Factory

> 2. Nivel de aplicación; Objetos
 
> 3. Definición;
"Patrón de diseño que provee una interfaz para crear familias de objetos relacionados o dependientes sin especificar su clase concreta."
> 4. Donde utilizarlo;
"Cuando se desee conseguir un sistema independiente en el aspecto de creación, como se componen y la representación de los productos."
"Desee un sistema con múltiples familias de productos."
"Un ejemplo de **Abstract Factory** se ve en el juego popular de _Super_ _Mario_ _Bros_ _Maker_ y su evolución en el tiempo, enfocado en el ámbito visual donde se combina gráficos, por temas  de distintos dispositivos en los que puede jugar _Mario_ _Bros_, por ejemplo las tuberías, las monedas etc."
> 5. Beneficios;
"Configuración de múltiples familias de diferentes objetos para la utilización en conjunto. Facilicita el cambio dado que es fabrica "
"Proporciona una biblioteca de clases de los productos solo mostrando las interfaces y las implementaciones ocultándolas." 

> 6. Inconvenientes
"Se crean sistemas altamente dependientes; por ejemplo cuando se añade un nuevo o se cambian los productos que existen afecta a las familias de productos ya creadas."

> 7. Estructura UML

Se presenta el diagrama UML obtenido de Wikipedia ![Abstract Factory](https://upload.wikimedia.org/wikipedia/commons/b/b7/Diagrama_Abstract_Factory.png)
Se presenta un ejemplo de la implementación de este patrón obtenido [5].

![Ejemplo de "Fabrica Abstracta"](https://www.tutorialspoint.com/design_pattern/images/abstractfactory_pattern_uml_diagram.jpg)



"Otro ejemplo podría ser como las aplicaciones cambien de visualización (día o noche)"
 

# Segundo patrón creacional seleccionado;

> 1. Nombre; 
"Singleton" "También conocido como instancia única"
> 2. Nivel de aplicación; "Objetos"
> 3. Definición [Si]; Es un patrón que garantiza que una clase "objeto" tenga una única instancia, proporcionando un acceso global a la clase instanciada.
> 4. Donde utilizarlo; Un ejemplo de utilización puede ser para registros de informacion por ejemplo los "logs" de un sistema, colas de impresión 
> 5. Beneficios; Mayor control de acceso a recursos compartido (archivos, bases de datos etc),
> 6. Inconvenientes; Al tener que instanciar las variables globales, se puede caer instanciaciones innecesarias (consumo de cache.

> 7. Estructura UML

Un ejemplo seria el siguiente en el cual se distinge la dado que 



https://www.youtube.com/watch?v=CVlpjFJN17U (Abstract Factory/Patrones de diseño)




