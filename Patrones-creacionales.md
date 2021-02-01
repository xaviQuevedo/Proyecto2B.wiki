Como breve introducción se explicara de forma general lo que son los **patrones creacionales.**
La toma de decisiones se la hace mediante herencia y delegación 
Nos sirven para la creación de grupos o familias _objetos_, p

> 1. Nombre; 
"Abstract Factory"

> 2. Nivel de aplicación;
"Objetos" 
 
> 3. Definición;
"Proporcionar una interfaz para crear grupos o familias de objetos relacionados o dependientes sin mencionar sus clases concretas, se consigue utilizando _encapsulamiento_ y _instanciación_ "
"Es un patrón de diseño que nos permite producir familias o grupos de objetos relacionados sin especificar sus clases concretas. Se lo"
 
> 4. Donde utilizarlo;
Este patrón puede ser utilizado, cuando se desee conseguir un sistema independiente (de como se crean, componen los "productos"), configurar múltiples familias de "productos" para utilizarlos en conjunto y por ultimo proporcionar una "biblioteca de clases de los productos y desee solo mostrar las interfaces y no las implementaciones".
Se busca implementar interfaces o clases abstractas para crear objetos relacionados que sean independientes de donde se implementara por poner "Un ejemplo podría ser un adaptador para bases de datos distintas como: _Oracle_, _MySQL_ etc. Otro ejemplo una pasarela de pago en linea _Paypal_, _Tarjeta_ _de_ _Debito_ _o_ _Crédito._"

> 5. Beneficios; 
"El cliente no conoce las clases especificas y concretas que son instanciadas"

> 6. Inconvenientes
"Se crean sistemas altamente dependientes"

> 7. Estructura UML
Se presenta el diagrama UML obtenido de [Figura 1](https://ptgmedia.pearsoncmg.com/images/excA_9780201633610/elementLinks/pg88fig01.jpg)
![Abstract Factory](https://ptgmedia.pearsoncmg.com/images/excA_9780201633610/elementLinks/pg88fig01.jpg)

Se presenta un ejemplo de la implementación de este patrón obtenido [5].

![Ejemplo de "Fabrica Abstracta"](https://ptgmedia.pearsoncmg.com/images/excA_9780201633610/elementLinks/pg87fig01.jpg)

# Segundo patrón creacional seleccionado;

> 1. Nombre; "Singleton"

> 2. Nivel de aplicación; Clase 
> 3. Definición [6]; Es un patrón que restringe la instanciación de una clase a una instancia única.
> 4. Donde utilizarlo; Un ejemplo de utilización puede ser para registros de "logs", colas de impresión 
> 5. Beneficios; 
> 6. Inconvenientes; Al tener que instanciar las variables globales, se puede caer instanciaciones innecesarias (consumo de cache).

> 7. Estructura UML


> Recursos para su explicación;

[1] https://en.wikipedia.org/wiki/Abstract_factory_pattern
[2] https://www.informit.com/articles/article.aspx?p=1398599 
[3] https://ed.team/blog/patrones-de-diseno-creacionales
[4] http://eii.ucv.cl/pers/guidi/cursos/estructuras/pdf/DesignPatternEs-001.pdf
[5] http://artemisa.unicauca.edu.co/~ahurtado/ingsoftware/PatronFabricaAbstracta.pdf
[6] https://en.wikipedia.org/wiki/Singleton_pattern
