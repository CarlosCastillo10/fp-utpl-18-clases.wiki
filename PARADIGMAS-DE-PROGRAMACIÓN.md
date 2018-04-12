# **PARADIGMAS DE PROGRAMACIÓN**
<div align="center">
<img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/paradigmas.png">
</div>

***
                                        
* Programación Dirigida por Eventos
* Programación Orientada a Objetos 
* Programación Procedimental              
* Programación Funcional                                                                           
* Programación Lógica                     
* Programación Dinámica
***
## Programación Dirigida por Eventos

> La programación dirigida por eventos es aquella que tanto estructura como la ejecución de los programas van determinados por los sucesos que ocurran en el sistema, definidos por el usuario o que ellos mismos provoquen.

> La gran diferencia entre la programación secuencial donde también puede haber una participación de una persona externa. Es que en la programación secuencial el programador determina las participaciones del usuario mientras que esto no ocurre en la programación dirigida por eventos.

> Los lenguajes de programación donde se puede realizar éste tipo de programación son:
> * Visual Basic
> * Javascript
> * Java(AWT,swing)
> * Visual C++
***
## Programación Orientada a Objetos
> Es un paradigma de programación que usa objetos y sus interacciones para diseñar aplicaciones y programas de computadora. 

> Un objeto no es más que un conjunto de variables (o datos) y métodos (o funciones) relacionados entre sí.Esta compuesto por sus atributos (estado) y lo que el objeto puede hacer (comportamiento)
> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Representacion_Objeto.png">
> </div>
> Los atributos del objeto (estado) y lo que el objeto puede hacer (comportamiento) están expresados por las variables y los métodos que componen el objeto respectivamente.

> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Objeto_Atributos_Metodos.png">
> </div>
> Tanto el objeto como los atributos y sus métodos van incluidos dentro de la llamada **CLASE**.

>  Una Clase es una plantilla que define las variables y los métodos que son comunes para todos los objetos de un cierto tipo.

> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Clase_Obejto.png">
> </div>
***
## Programación Procedimental
> La programación procedimental consiste en basarse de un número muy bajo de expresiones repetidas, englobarlas todas en un procedimiento o función y llamarlo cada vez que tenga que ejecutarse.

> Utilizar este tipo de programación puede resultar muy útil a la hora de programar grandes proyectos, ya que se crea una inmensa biblioteca de funciones especiales para procedimientos utilizados con frecuencia dentro del programa.

> ### -->Ventajas:
> * Los errores son fáciles de detectar
> * Búsqueda más exacta de los errores
> * Son menos frecuentes los errores
> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Paragima_Procedimental.png">
> </div>
***
## Programación Funcional
> Está centrada en funciones. En este esquema, la función siempre representará la relación entre una entrada y una salida, tal como en matemáticas, en las que tienes que si a una función introduces un valor X, obtendrás como resultado un valor Y.
> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/PF_Funciones.png">
> </div>
> los lenguajes de programación puramente funcionales tienen algunas características que los hacen tan únicos:

> * * No hay ciclos. La programación funcional hace uso de la recursividad, que como ya vimos, es una herramienta muy poderosa cuando de expresar problemas se trata.

> * * No hay variables ni asignaciones… o bueno, mejor dicho: inmutabilidad. Una vez que un valor ha sido establecido y almacenado este no puede ser cambiado a lo largo de la ejecución del programa del bloque del programa en el que fue definido.

> * * No tienen estados, evita los efectos colaterales. En la programación funcional, el llamar a una función multiples veces con las mismas entrdas siempre devolverá los mismos resultados, estos no se verán influenciados por condiciones externas o estados almacenados previamente.

> Las grandes ventajas de usar la programación funcional son:
> * * El poder ejecutar nuestros programas en entornos que favorecen la ejecución paralela, por aquello de que no existe la posibilidad de que el resultado de una función se vea afectada por elementos externos a ella.

> * * Y en general un código más reducido, puesto que se le especifica al programa qué es lo que tiene que hacer y no cómo hacerlo.

> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Diferencia_PF.png">
> </div>
> Éstos son algunos de los lenguajes que abarcan este tipo de programación:

> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Lenguajes_PF.png">
> </div>
***
## Programación Lógica

> Se basa en la declaración de hechos y reglas que permiten ir creando lo que para nosotros sería el conocimiento.
> La ecuación de Robert Kowalski establece la idea esencial de la programación lógica:
> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Formula_PL.png">
> </div>
###   -->Características:
> * Unificación de términos
> * Mecanismos de inferencia automática
> * Recursión como estructura de control básica
> * Visión lógica de la computación

> Las sentencias en los lenguajes declarativos se entienden sin necesidad de hacer referencia al nivel máquina. Un programa escrito en un lenguaje declarativo, por tanto, es, en sí mismo una descripción formal de la resolución de un programa.

> Los conocimientos son representados en forma de regla del tipo antecedente consecuente. donde en el antecedente viene la descripción de un hecho y en el consecuente la acción a ejecutar la cual produce nuevos hechos 

> Algunos de los lenguajes de programación donde se puede aplicar este paradigma son:
> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/Lenguajes_PL.png">
> </div>
***
## Programación Dinámica
> La programación dinámica es un enfoque general para la solución de problemas en los que es necesario tomar decisiones en etapas sucesivas. Las decisiones tomadas en una etapa condicionan la evolución futura del sistema, afectando a las situaciones en las que el sistema se encontrará en el futuro, y a las decisiones que se plantearán en el futuro.

> La programación dinámica es un método para reducir el tiempo de ejecución de un algoritmo.

> Para la resolución de problemas mediante esta técnica se necesita separar el problema por etapas en la cual se necesita una serie de estados (decisiones)  para tomar la decisión optima para las etapas futuras.

> <div align="center">
> <img src="https://github.com/CarlosCastillo10/fp-utpl-18-clases/raw/master/ProgramacionDinamica2.0.png">
> </div> 

***

## BIBLIOGRAFÍA
> Campos, O. (2011). Introducción a la programación dirigida por eventos. Genbetadev.com. Recuperado 11 Abril 2018, a partir de https://www.genbetadev.com/paradigmas-de-programacion/introduccion-a-la-programacion-dirigida-por-eventos

> Programación dirigida por eventos. (2013). prezi.com. Recuperado 11 Abril 2018, a partir de https://prezi.com/lijgsvjo7hfe/programacion-dirigida-por-eventos/

> Programación dirigida por eventos. Los diccionarios y las enciclopedias sobre el Académico. Recuperado 11 Abril 2018, a partir de http://www.esacademic.com/dic.nsf/eswiki/960971#sel

> Izquierdo, L. Mmc.geofisica.unam.mx. Recuperado 11 Abril 2018, a partir de http://mmc.geofisica.unam.mx/acl/MaterialCursos/POO-Java/POO_0.pdf

> Gonzalez, A. Que es P.O.O. PROGRAMACION ORIENTADA A OBJETOS. Recuperado 11 Abril 2018, a partir de https://algonzalezpoo.wordpress.com/que-es-poo/

>  Alvarez, M. (2001). Qué es la programacion orientada a objetos. DesarrolloWeb.com. Recuperado 11 Abril 2018, a partir de https://desarrolloweb.com/articulos/499.php

> Mosqueira, E. Quegrande.org. Recuperado 11 Abril 2018, a partir de http://quegrande.org/apuntes/EI/1/EDI/teoria/07-08/tad_-_introduccion.pdf

> Becerro, R. (2016). Qué es la programación funcional y por qué deberías usarla - Paradigma. Paradigma. Recuperado 11 Abril 2018, a partir de https://www.paradigmadigital.com/dev/la-programacion-funcional-deberias-usarla/

> Díaz, E. (2012). Qué es la Programación Funcional? - La Sombra de Dijkstra. Programando.org. Recuperado 11 Abril 2018, a partir de http://www.programando.org/blog/2012/11/que-es-la-programacion-funcional/

> La programación funcional. That C# guy. Recuperado 11 Abril 2018, a partir de https://thatcsharpguy.com/tv/funcional/
> Rivadeneira, G. (2008). Ucasal.edu.ar. Recuperado 11 Abril 2018, a partir de https://www.ucasal.edu.ar/htm/ingenieria/cuadernos/archivos/3-p63-Rivadera.pdf

> Amzi.com. Recuperado 11 Abril 2018, a partir de http://www.amzi.com/articles/code07_whitepaper.pdf

> Castro, K., & Rojas, J. Programación Lógica. Ferestrepoca.github.io. Recuperado 11 Abril 2018, a partir de http://ferestrepoca.github.io/paradigmas-de-programacion/proglogica/logica_teoria/lang.html

> Madruga, A. (2008). ¿Que es la programación lógica?. Soy un cibernético. Recuperado 11 Abril 2018, a partir de https://cibernetica.wordpress.com/2008/02/22/programacion-logica/

> Cardona, J. (2015). Diposit.ub.edu. Recuperado 11 Abril 2018, a partir de http://diposit.ub.edu/dspace/bitstream/2445/64643/1/memoria.pdf

> Programación Procedimental. (2013). prezi.com. Recuperado 11 Abril 2018, a partir de https://prezi.com/pa-pzgl9tnf2/programacion-procedimental/

> Perez, I., & Monrroy, J. 1.1.2 Programación Procedimental. Cidecame.uaeh.edu.mx. Recuperado 11 Abril 2018, a partir de http://cidecame.uaeh.edu.mx/lcc/mapa/PROYECTO/libro32/autocontenido/autocon/112_program

> Programación funcional. (2018). Ast.wikipedia.org. Recuperado 11 Abril 2018, a partir de https://ast.wikipedia.org/wiki/Programaci%C3%B3n_funcional

> Programación dinámica. Es.slideshare.net. Recuperado 11 Abril 2018, a partir de https://es.slideshare.net/elmergabrielchanpech/programacin-dinmica-15433493

> Quesada, V., & Vergara, J. PROGRAMACI�N DIN�MICA. Eumed.net. Recuperado 11 Abril2018, a partir de http://www.eumed.net/libros-gratis/2006c/216/1j.htm

> Flores, I. (2015). Ingenieria.unam.mx. Recuperado 11 Abril 2018, a partir de http://www.ingenieria.unam.mx/sistemas/PDF/Avisos/Seminarios/SeminarioV/Sesion6_IdaliaFlores_20abr15.

***





















