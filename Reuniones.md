
# REUNIÓN #1 (25/10/2023)

En esta reunión realizamos las siguientes actividades:
* Analizamos el enunciado con detalle dividiéndonos la carga de trabajo 
* Establecimos los grupos para cada subtarea de las iteraciones.
* Asignamos un horario fijo para las reuniones entre todos siendo los miércoles a las 11:30 horas 
* Nos familiarizamos con la tecnología de GitHub y con la herramienta Visual Paradigm

La reunión duro 1,5 horas y asistió todo el equipo 

# REUNIÓN #2 (30/10/2023)

En esta reunión realizamos las siguientes actividades:
* Comentamos entre todos los requisitos funcionales para ver los distintos puntos de vista del equipo. 
* Nos repartimos nuevas tareas para realizar en grupos y así avanzar de forma paralela. Las tareas fueron las siguientes:
  * Especificación detallada de cada requisito funcional 
  * Mapeo de los requisitos funcionales a casos de uso
  * Familiarización del uso de GitHub junto al entorno eclipse
  * Planificación de los casos de usos

La reunión duro 1 hora y asistió todo el equipo 

# REUNIÓN #3 (08/11/2023)

En esta reunión pusimos en común todo lo que habíamos hecho en cada grupo para así discutir las dudas que hayan podido surgir en cada grupo.
Entre todos nos dimos cuenta de que las prioridades de los casos de usos teníamos que modificarlas por lo que reabrimos el issue de la planificación:
[Planificación de los casos de uso #10](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/10), además modificamos las iteraciones y la planificación teniendo en cuenta las nuevas prioridades 

Luego comenzamos a repartir las siguientes tareas para ponernos a trabajar en grupos, estas tareas fueron:
 * [Diagramas de casos de uso](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/13) 
 * [Configuración de las Issues y ramas](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/12) 
 * [Configuración del plan de versiones](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/11)

Por último, a lo largo de esta semana y durante la reunión, nos hemos dado cuenta de la necesidad de documentar cada acción en GitHub, ya sean en las `issues`, en la `documentación` o en la `wiki`. Esto nos permitirá tener un seguimiento desde un mismo canal de comunicación, todas las decisiones tomadas y su correspondiente justificación.

La reunión duro 1 hora y asistió todo el equipo 


# REUNIÓN #4 (15/11/2023)

En esta reunión discutimos unas dudas que teníamos de los diagramas de casos de uso, poniendo todos nuestros puntos de vista nos dimos cuenta de unos errores que hemos documentado en el issue: [Diagramas de casos de uso](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/13). Discutimos sobre las calidades de software con las que va a contar nuestro proyecto y repartimos las nuevas tareas las cuales fueron:

* [Creación del calendario ](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/16)
* [Características de calidad del software](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/15)
* [Corrección de los casos de uso ](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/13)

La reunión duro 1 hora y asistió todo el equipo 

# REUNIÓN #5 (22/11/2023)

En esta reunión pusimos en común los conceptos que obtuvimos de la retroalimentación en la sesión de laboratorio con el profesor la cual nos ayudo a enfocar de otra forma algunas cosas donde reabrimos los correspondientes issues para cambiar el enfoque en ellos:

* [Planificación](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/16)
* [Configuración de las ramas](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/12)
* [Configuración de las versiones](https://github.com/JorgeArroyo33/ISO2-2023-B04/issues/11)

Tras discutir como plantear las anteriores issues que fueron reabiertas nos pusimos a modificarlas. La reunión duro 1,5 horas y asistimos todos los integrantes 

# REUNIÓN #6 (29/11/2023)

Tras el surgimiento de unas dudas tuvimos que preguntarle a nuestro profesor el cual nos hizo enfocar la configuración del proyecto de otra manera.

Hemos actualizado [Definición de ramas](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Configuraci%C3%B3n-Del-Plan#2-definici%C3%B3n-de-ramas) lo cual nos hace enfocar tanto el análisis y el diseño de otra manera acorde a los sistemas que representan cada rama, como resultado la implementación también tendría una vista diferente a la anterior. 

La reunión duro 1 hora y asistió todo el equipo             


# REUNIÓN #7 (07/12/2023)

En esta reunión decidimos la forma final en la que vamos a ir organizando todos los componentes de nuestro proyecto, quedando se la siguiente manera.

**SERVIDOR**
* `Componente 1` (Server_Autenticar): Este componente agrupará todos los requisitos relacionados con el servicio de autenticación del servidor. Los requisitos pertenecientes a este componente son: RF.S.01.
* `Componente 2` (Server_Eventos): Este componente agrupará todos los requisitos relacionados con los eventos. Los requisitos pertenecientes a este componente son: RF.S.15, RF.S.14, RF.S.07 y RF.S.16.
* `Componente 3` (Server_Encuestas_Calidad): Este componente agrupará todos los requisitos relacionados con las encuestas de calidad. Los requisitos pertenecientes a este componente son: RF.S.05 y RF.S.06.
* `Componente 4` (Server_Asistencia): Este componente agrupará todos los requisitos relacionados con la                  asistencia. Los requisitos pertenecientes a este componente son: RF.S.02, RF.S.03, RF.S.04, RF.S.11 y RF.S.12 y RF.S.13.
* `Componente 5` (Server_Cursos): Los requisitos pertenecientes a este componente son: RF.S.08.
* `Componente 6` (Server_Informes): Los requisitos pertenecientes a este componente son: RF.S.09.
* `Componente 7` (Server_Calendario): Los requisitos pertenecientes a este componente son: RF.S.10.

**ORGANIZADOR**
* `Componente 1` (User_Autenticar): Este componente es común a todos los tipos de usuario. Los requisitos pertenecientes a este componente son: RF.U.01.
* `Componente 2` (Organizador_Eventos): Este componente agrupará todos los requisitos relacionados con los eventos del sistema del organizador. Los requisitos pertenecientes a este componente son: RF.O.01, RF.0.02 y RF.0.07.
* `Componente 3` (Organizador_Certificado_Asistencia): Los requisitos pertenecientes a este componente son: RF.O.03 y RF.O.04.
* `Componente 4` (Organizador_Encuestas_Calidad): Los requisitos pertenecientes a este componente son: RF.O.05 y RF.O.06.

**GESTOR**
* `Componente 1` (User_Autenticar): Este componente es común a todos los tipos de usuario. Los requisitos pertenecientes a este componente son: RF.U.01.
* `Componente 2` (Gestor_Cursos): Los requisitos pertenecientes a este componente son: RF.GE.01.
* `Componente 3` (Gestor_Informes): Los requisitos pertenecientes a este componente son: RF.GE.02.

**ASISTENTE**
* `Componente 1` (User_Autenticar): Este componente es común a todos los tipos de usuario. Los requisitos pertenecientes a este componente son: RF.U.01.
* `Componente 2` (Asistente_Calendario): Los requisitos pertenecientes a este componente son: RF.AE.01.
* `Componente 3` (Asistente_Eventos): Los requisitos pertenecientes a este componente son: RF.AE.02.
* `Componente 4` (Asistente_Asistencia): Los requisitos pertenecientes a este componente son: RF.AE.03, RF.AE.04 y RF.AE.05 .

Esto supondría que en distintas iteraciones podamos tocar un mismo componente, lo que provocaría que este cambiase de una versión a otra. Ej: la it2 desarrolla la funcionalidad de abrir evento por parte del organizador (pertenece al componente Organizador_Eventos) y la it3 desarrolla la funcionalidad de gestionar los eventos (también pertenece al componente Organizador_Eventos). De este modo, al acabar la iteración 2 tendremos el componente Organizador_Eventos 0.1.0 y al acabar la iteración 3, este pasará a ser el componente Organizador_Eventos 0.2.0.

Además, a nivel de ramas, se podría hacer de la siguiente forma:
- Se mantienen la rama main y las ramas de cada sistema (Servidor, Usuario, Organizador, Gestor y Asistente).
- De cada sistema, se abrirá una rama con el nombre del componente que vamos a desarrollar. Por ejemplo, para la iteración 2 se abrirá una rama desde Organizador que se llame Organizador_Eventos.
- Dentro de cada rama de componente, se abrirá una rama para desarrollar la funcionalidad correspondiente. Por ejemplo, en la iteración 2, de la rama Organizador_Eventos, saldrá otra rama llamada Abrir_Evento.
- Al acabar la iteración, se hará merge de la rama de funcionalidad a la de componente y, posteriormente, se hará otro merge de la rama de componente a la del sistema.

Aclarado este punto, decir que la reunión duro 1 hora y asistieron todos los componentes del grupo.

Todos estos cambios nos hizo rehacer todo lo relacionado con la implementación, lo que hemos hecho es a la hora de separar los sistemas, en el lado del servidor podemos ver como cambiamos la forma de implementar lo cual queda explicado en este [comit](https://github.com/JorgeArroyo33/ISO2-2023-B04/commit/cb3ca146b3e4e3c553d09d0661e964adfb3136d2)  


# REUNIÓN #8 (14/12/2023)

Con los cambios de la reunión anterior referentes a separar el proyecto en sistemas, tuvimos que modificar las iteraciones anteriores las cuales las habíamos hecho todos los sistemas en un proyecto. La nueve forma de organización consistirá en separar por proyectos cada sistema, estos sistemas o proyectos a la vez tendrán distintos módulos que implementaran la funcionalidad referente a ese módulo. Tu vimos el inconveniente de habernos dado cuenta durante la iteración 6 de la importancia de separar en módulos y proyectos por lo que como he comentado antes tuvimos que modificar ramas y proyectos, esto dio resultado a los siguientes comits lo cuales lo vamos a mostrar en esta parte para que sea mas fácil la evaluación de esta practica:

* [Comit referente al servidor](https://github.com/JorgeArroyo33/ISO2-2023-B04/commit/cb3ca146b3e4e3c553d09d0661e964adfb3136d2) 
* [Comit referente al organizador](https://github.com/JorgeArroyo33/ISO2-2023-B04/commit/6becf6fb18d685d547484e722b555daef95fface)

Estos cambios nos hizo entender y solucionar problemas que nos habían surgido a la hora de sincronizar proyectos con GitHub desde eclipse o problemas de cambios de ramas ya que al entender la importancia de separar en sistemas no surgieron problemas. Lo único que nos impidió seguir la planificación de iteraciones anteriores a este cambio de mentalidad ya que nos obligo a rehacer esas iteraciones y que la fecha de estas fuera posterior a la acordada en la planificación.

La reunión duro una hora y acudieron todos los integrantes del grupo.


# REUNIÓN #9 (20/12/2023)

En esta reunión hemos decidido quedarnos en la iteración 9 y no implementar mas funcionalidades, solo tenemos que sacar las versiones Alpha y Beta a partir de esta iteracción y probarlas haciendo el apartado de testing correspondiente.

También solucionamos algunos fallos que algunos de los compañeros tenían en cuanto al uso del JUnit en Maven y de la generación de la página que nos indica la cobertura del código.

Por último comentamos algunas cosas que nos faltaban por pulir del proyecto y tomamos las decisiones oportunas para dejar esas "cosas" solventadas.

La reunión duró una hora y acudieron todos los integrantes del grupo.