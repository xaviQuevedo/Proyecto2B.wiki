Los patrones de **creación** nos proveen soluciones que se enfocan al proceso de creación de un objeto. Logrando un sistema independiente de como sus objetos son creados.

> 1. Nombre; 
"Abstract Factory"
"También mencionado como KIT"

> 2. Nivel de aplicación;
"Objetos" 
 
> 3. Definición;
"Patrón de diseño que provee una interficie o interfaz para crear familias de objetos relacionados o dependientes sin especificar su clase concreta."
 "Proporcionar una interfaz para crear grupos o familias de objetos relacionados o dependientes sin mencionar sus clases concretas, se consigue utilizando _polimorfismo_ y _instanciación_ "
 
> 4. Donde utilizarlo;
"Cuando se desee conseguir un sistema independiente en el aspecto de creación, como se componen y la representación de los productos."
"Desee un sistema con múltiples familias de productos."

> 4.2. configurar múltiples familias de "productos" para utilizarlos en conjunto y por ultimo 
Se busca implementar interfaces o clases abstractas para crear objetos relacionados que sean independientes de donde se implementara por poner "Un ejemplo podría ser un adaptador para bases de datos distintas como: _Oracle_, _MySQL_ etc. Siguiendo con el ejemplo de las Bases de Datos una pasarela de pago en linea _Paypal_, _Tarjeta_ _de_ _Debito_ _o_ _Crédito._"

> 5. Beneficios;
"Configuración de múltiples familias de diferentes objetos para la utilización en conjunto. Facilicita el cambio dado que es fabrica "
"Proporciona una biblioteca de clases de los productos solo mostrando las interfaces y las implementaciones ocultándolas." 

> 6. Inconvenientes
"Se crean sistemas altamente dependientes; por ejemplo cuando se añade un nuevo o se cambian los productos que existen afecta a las familias de productos ya creadas."

> 7. Estructura UML
Se presenta el diagrama UML obtenido de Wikipedia ![Abstract Factory](https://upload.wikimedia.org/wikipedia/commons/b/b7/Diagrama_Abstract_Factory.png)
Se presenta un ejemplo de la implementación de este patrón obtenido [5].

![Ejemplo de "Fabrica Abstracta"](https://ptgmedia.pearsoncmg.com/images/excA_9780201633610/elementLinks/pg87fig01.jpg)

> 8. Recursos
"Un ejemplo de **Abstract Factory** se ve en el juego popular de _Super_ _Mario_ _Bros_ _Maker_ y su evolución en el tiempo, enfocado en el ámbito visual donde se combina gráficos, por temas  de distintas dispositivos en los que puede jugar _Mario_ _Bros_, por ejemplo las tuberías, las monedas etc."
"Otro ejemplo podría ser como las aplicaciones cambien de visualización (día o noche)"
 

# Segundo patrón creacional seleccionado;

> 1. Nombre; 
"Singleton"
"También conocido como instancia única"
> 2. Nivel de aplicación; Objetos
> 3. Definición [Si]; Es un patrón que garantiza que una clase "objeto" tenga una única instancia, proporcionando un acceso global a la clase instanciada.
> 4. Donde utilizarlo; Un ejemplo de utilización puede ser para registros de informacion por ejemplo los "logs" de un sistema, colas de impresión 
> 5. Beneficios; Mayor control de acceso a recursos compartido (archivos, bases de datos etc),
> 6. Inconvenientes; Al tener que instanciar las variables globales, se puede caer instanciaciones innecesarias (consumo de cache.

> 7. Estructura UML

Un ejemplo seria el siguiente en el cual se distinge la dado que 

> Recursos para explicación de los patrones _Abstract_ _Factory_ y _Singleton_;


https://www.youtube.com/watch?v=CVlpjFJN17U (Abstract Factory/Patrones de diseño)


[1] https://en.wikipedia.org/wiki/Abstract_factory_pattern*
[2] https://www.informit.com/articles/article.aspx?p=1398599 
[3] https://ed.team/blog/patrones-de-diseno-creacionales
[4] http://eii.ucv.cl/pers/guidi/cursos/estructuras/pdf/DesignPatternEs-001.pdf
[5] http://artemisa.unicauca.edu.co/~ahurtado/ingsoftware/PatronFabricaAbstracta.pdf 
    https://refactoring.guru/es/design-patterns/abstract-factory/python/example
    https://www.ecotec.edu.ec/documentacion/investigaciones/docentes_y_directivos/articulos/6177_TRECALDE_00294.pdf
    https://refactoring.guru/es/design-patterns/abstract-factory
https://ocw.unican.es/pluginfile.php/1403/course/section/1792/is1_t06_Patrones.pdf*
==============================
[6] https://en.wikipedia.org/wiki/Singleton_pattern

[Si] https://refactoring.guru/es/design-patterns/singleton
https://www.youtube.com/watch?v=LIeyOchFu6U

