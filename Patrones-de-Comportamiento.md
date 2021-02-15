Los patrones de *comportamiento* se pueden interpretar como una solución enfocado a los aspectos de interacción y responsabilidades entre _clases_ y _objetos._

> 1. Nombre; 
> Memento

> 2. Nivel de aplicación; 
> Objetos

> 3. Definición; 
> Patrón de diseño de comportamiento permite guardar y restaurar el estado previo de un objeto sin relevar los detalles de su implementación.

> 4. Donde utilizarlo; 
> Un ejemplo de **Memento** se lo puede analizar en las teclas _Ctrl_ + _Z_ y _Ctrl_ + _Y_, en el cual nos permite volver a un estado anterior pasado o  estado en el presente.

> 5. Beneficios;
> Nos permite recuperar estados de un objeto partiendo del estado anterior.

> 6. Inconvenientes;
> Al tener sistemas grandes con bastante información guardada, seria muy costoso recuperar consumiendo recursos, tiempo etc.

> 7. Estructura UML;
> Se presenta el diagrama UML ![UML "Memento"](https://www.tutorialspoint.com/design_pattern/images/memento_pattern_uml_diagram.jpg).

 ========================================================
> 1. Nombre; 
> Chain of Responsibility

> 2. Nivel de aplicación; 
> Objetos

> 3. Definición; 
> Permite pasar solicitudes a lo largo de la cadena de controladores.

> 4. Donde utilizarlo(Modificar); 
> Un ejemplo de utilización puede ser para registros de información por ejemplo los "logs" de un sistema, colas de impresión 

> 5. Beneficios (Modificar); 
> Mayor control de acceso a recursos compartido (archivos, bases de datos etc.)

> 6. Inconvenientes(Modificar); 
> Al tener que instanciar las variables globales, se puede caer instanciaciones innecesarias (consumo de cache.

> 7. Estructura UML(Modificar);
> Se presenta el diagrama UML ![UML "Chain of responsability"](https://media.geeksforgeeks.org/wp-content/uploads/desigmpatternuml1.png).
