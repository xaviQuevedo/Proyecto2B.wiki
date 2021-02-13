Los patrones de **creación** proporciona diferentes maneras de la creación de objetos.

> 1. Nombre; 
> Abstract Factory

> 2. Nivel de aplicación; 
> Objetos

> 3. Definición; 
> Patrón de diseño que provee una interfaz para crear familias de objetos relacionados o dependientes sin especificar su clase concreta.7

> 4. Donde utilizarlo; 
> Cuando se desee conseguir un sistema independiente en el aspecto de creación, como se componen y la representación de los productos.
> Desee un sistema con múltiples familias de productos.
> Un ejemplo de **Abstract Factory** se ve en el juego popular de _Super_ _Mario_ _Bros_ _Maker_ y su evolución en el tiempo, enfocado en el ámbito visual donde se combina gráficos, por temas  de distintos dispositivos en los que puede jugar _Mario_ _Bros_, por ejemplo las tuberías, las monedas etc.

> 5. Beneficios;
> Configuración de múltiples familias de diferentes objetos para la utilización en conjunto. Facilicita el cambio dado que es fabrica "
> Proporciona una biblioteca de clases de los productos solo mostrando las interfaces y las implementaciones ocultándolas." 

> 6. Inconvenientes;
> Se crean sistemas altamente dependientes; por ejemplo cuando se añade un nuevo o se cambian los productos que existen afecta a las familias de productos ya creadas."

> 7. Estructura UML
> Se presenta el diagrama UML ![UML "Fabrica Abstracta"](https://sourcemaking.com/files/v2/content/patterns/Abstract_Factory.png)
 
=====================================

> 1. Nombre; 
> Singleton

> 2. Nivel de aplicación; 
> Objetos

> 3. Definición; 
> Es un patrón que garantiza que una clase "objeto" tenga una única instancia, proporcionando un acceso global a la clase instanciada.

> 4. Donde utilizarlo; 
> Un ejemplo de utilización puede ser para registros de información por ejemplo los "logs" de un sistema, colas de impresión 

> 5. Beneficios; 
> Mayor control de acceso a recursos compartido (archivos, bases de datos etc.)

> 6. Inconvenientes;
> No permite que las ejecuciones sean en paralelo, dado que enfoca a los recursos compartidos impidiendo que se haga de forma paralela, disminuyendo la capacidad de la aplicación generando cuellos de botellas.

> Al tener que instanciar las variables globales, se puede caer instanciaciones innecesarias (consumo de cache).

> 7. Estructura UML
> Se presenta el diagrama UML ![UML "Singleton"](https://www.tutorialspoint.com/design_pattern/images/singleton_pattern_uml_diagram.jpg)
