Los patrones **estructurales** se preocupan de conectar las clases y objetos se componen para formar estructuras de mayor tamaño.

1. Nombre: 
> Adapter

2. Nivel de aplicación; 
> Clases y Objetos.

3. Definición;
> Es un patrón que permite la colaboración entre objetos con interfaces incompatibles.

4. Donde utilizarlo; 
> Cuando ya tenga un sistema construido donde tenga distintas clases (no puedan comunicarse) y el cliente espera que trabajen juntas.

5. Beneficios; 
> Flexibilidad para que un adaptador puede unir varias clases.
6. Inconvenientes; 
> Se añade cierta dificultad al diseño, es considerado como un parche (donde hay un mal diseño).

7. Estructura UML;
> Se presenta el diagrama UML 
![UML "Adapter"](https://www.tutorialspoint.com/design_pattern/images/adapter_pattern_uml_diagram.jpg).


1. Nombre; 
> Decorator.

2. Nivel de aplicación; 
> Objetos
3. Definición 
> Patrón que permite añadir funcionalidades a objetos colocando estos objetos dentro de objetos encapsuladores especiales que contienen estas funcionalidades.
4. Donde utilizarlo; 
> Cuando mediante herencia se hace complicado añadir funcionalidades.
5. Beneficios;
> Nos permite extender funcionalidades de las clases sin recurrir a la herencia.
> No permitir ocultar cierta información al cliente.
6. Inconvenientes; 
> Al utilizar este patrón es mas difícil aprender (entenderlo) el sistema donde se lo implemento y realizar cambios.
7. Estructura UML;
> Se presenta el diagrama UML
![UML "Decorator"](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e9/Decorator_UML_class_diagram.svg/758px-Decorator_UML_class_diagram.svg.png).
