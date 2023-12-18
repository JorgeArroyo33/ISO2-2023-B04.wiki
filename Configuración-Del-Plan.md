# 1. Gestión de las Issues

Una de las herramientas fundamentales para la gestión de nuestro proyecto serán las `Issues`. Gracias a ellas, se facilitará la comunicación y la coordinación entre los integrantes del equipo de trabajo, ya que, en estas, se registrarán todas la tareas o actividades a realizar por cada integrante del equipo, posibles errores encontrados en dichas tareas, ideas propuestas, etc.

Para clasificar las distintas `Issues`, además del título y los integrantes a los que se le asigna esta, hemos decidido crear etiquetas. Las etiquetas utilizadas a lo largo del proyecto son las siguientes:

- `Documentación`: Aplicada a Issues vinculadas a la creación de documentación sobre las tecnologías utilizadas en el proyecto.

- `Eclipse IDE`: Esta etiqueta se ha utilizado en todas aquellas `Issues` en las que se realice alguna tarea relacionada con el entorno de desarrollo *Eclipse*.

- `Requisitos`:  Indica tareas asociadas a los requisitos del proyecto.

- `Casos de Uso`: Esta etiqueta sirve para indicar que la tarea que se va a realizar tiene que ver con los casos de uso.

- `Versioning`: Esta etiqueta se utiliza para indicar que la tarea que se va a realizar está relacionada con la documentación sobre las versiones utilizadas.

- `Configuración`: Aplicada en tareas relacionadas con la configuración de distintos aspectos del proyecto.

En cuanto a la asignación de estas `Issues`, llegamos a acuerdos durante las reuniones semanales que realizamos regularmente. Buscamos dividir las tareas según el grado de dificultad y complejidad, asignándolas a varios miembros del equipo para procurar que haya distintos puntos de vista.

Además, periódicamente, cada miembro del proyecto intenta revisar los problemas o soluciones planteadas por los compañeros que trabajan en otra *issue* para ofrecer otra perspectiva y comentarla en el caso de desacuerdo.

# 2. Definición de ramas

En este apartado, se describirá la estructura de ramas propuesta para nuestro proyecto basada en el desarrollo iterativo e incremental propio del Proceso Unificado de Desarrollo (PUD). Se utilizarán cuatro tipo de ramas: `main`, ramas de componente o grupo funcional, ramas de testing, `documentacion` y `master`.

## Rama *main*

La rama `main` será la rama principal y base del proyecto. En ella, se encontrará el código correspondiente a cada módulo del desarrollo a medida de que se vayan completando. Cada iteración se integrará en esta rama con el fin de que al final del proyecto, esta rama almacene todo el código generado.


## Ramas de servidor
En esta rama vamos a subir todo el código que tenga relacion con el sistema del servidor, el cual trabaja por asi decirlo de forma independientes con los otros tres sistemas que tenemos presentes en el proyecto.
A su vez, dentro de esta rama vamos a tener mas subramas que salen de esta, las cuales cada una de ellas será un componente.

### Rama Server_Autenticar
Esta rama va a servir para implementar las funcionalidades en el lado del servidor correspondiente con la iteración 1.

### Rama Server_Eventos
Esta rama va a a estar abierta desde la iteracion 2 hasta la 12, pero solo vamos a implementar funcionalidades en las iteraciones 2, 3, 9 y 12, y se va a implementar **abrir_evento_server**, **gestionar_eventos_server**, **gestionar_consulta_server** y **consultar_eventos_disponibles_server**.

### Rama Server_Cursos
Esta rama solo va a estar abierta en una iteracion, que es en la 4, en la que se va a implementar la funcionalidad de **asigar_persona_curso_server**.

### Rama Server_Asistencia
Esta rama va a estar abierta desde la iteracion 5 hasta la 7, y va a incluir las funcionalidades de **solicitar_y_firmar_certificado_server**, **confirmacion_asistencia_server** y **solicitar_certificado_asistencia_server**.

### Rama Server_Encuentas_Calida
Esta rama ya va a estar abierta desde la iteracion 8 hasta el final, que seria la iteracion 13. Vamos a implementar las funcionalidades de **encuesta_de_calidad_server** y **generar_encuesta_de_calidad_server**.

### Rama Server_Informes
Esta rama solo va a estar abierta en una iteracion y es en la 10, que va a implementar las funcionalidad de **informes_server**.

### Rama Server_Calendario
Por último vamos a tener esta rama que va a estar en la iteracion 11 y va a implementar la funcionalidad de **gestionar_calendario_eventos_server**


## Rama de gestor de eventos

Rama que se correspondes con el usuario que gestiona los eventos, en esta rama encontraremos el código correspondiente con las funcionalidades que tiene este tipo de usuario. Para poder implementar las diferentes funcionalidades vamos a ir abriendo subramas a partir de esta, las cuales cada una de ellas será un componente.

### Rama Gestor_Cursos
Esta rama se va a abrir en la iteración 4, y se va a cerrar también en esta misma iteracion. Aquí vamos a implementar la funcionalidad de **asignar_persona_curso_gestor**.

### Rama Gestor_Informes
Esta rama se va a abrir en la iteración 10 y se va a cerrar en esta misma iteracion. Vamos a implementar la funcionalidad de **informes_gestor**.

## Rama de organizador de eventos

Esta es otra de las subramas de la rama *usuarios*, en la cual vamos a encontrar funcionalidades que son propias de este tipo de usuario pero que ninguno de los otros dos tipos posee. Las funcionalidades se iran implementando en subramas que salen de esta, las cuales cada una de ellas será un componente.

### Rama Organizador_Eventos
Esta rama se abrirá en la iteración 2 y se cerrará en la 9. Implementará las funcionalidades de **abrir_evento_organizador**, **gestionar_eventos_organizador** y **gestionar_consulta_organizador**.

### Rama Organizador_Certificado_Asistencia
Esta rama va a ser abierta en la iteración 5 y será cerrada en esta misma iteración. Va a implementar la funcionalidad **solicitar_y_firmar_certificado_organizador**.

### Rama Organizador_Encuestas_Calidad
Esta rama la vamos a abrir en la iteración 8 y se va a cerrar en la 13. Va a contener las funcionalidades de **encuesta_calidad_organizador** y **gestionar_encuesta_calidad_organizador**. 

## Rama de asistente a eventos

En esta ultima subrama, vamos a introducir los módulos correspondientes con el usuario que tiene el rol de asistente a eventos, que son módulos independientes de los que encontraremos en las ramas anteriores. Dichos módulos estarán en subramas que van a salir de esta, es decir, cada módulo sera una rama que sale de esta misma.

### Rama Asistente_Asistencia
Esta rama la vamos a abrir en la iteración 6 y la vamos a cerrar en la 7. Va a contener las funcionalidades de **confirmacion_asistencia_asistente** y **solicitar_certificado_asistencia_asistente**.

### Rama Asistente_Calendario
Esta rama se va a abrir en la iteracción 11 y se va a cerrar en esta misma iteracción. Contendra las funcionalidades de **gestionar_calendario_eventos_asistente**.

### Rama Asistente_Eventos
Esta rama se va a abrir en la iteracion 12 y se va a cerrar en esta misma iteracción. Aquí vamos a implementar la funcionalidad de **consultar_eventos_disponibles_asistente**. 

## Rama *documentacion*

Esta rama estará destinada al almacenamiento de la documentación del proyecto. En esta rama se agregarán todos los archivos generados por Visual Paradigm generados en la etapa de *Requisitos*, *Análisis* y *Diseño* de cada iteración. 

Para la creación de esta rama, se utilizarán los pasos comentados anteriormente.

## Rama *master*

La rama `master` se concibe como la rama de producción, donde se encuentra el código que está listo para ser desplegado en un entorno de producción. En esta rama se encontrarán las versiones de nuestro producto que se pueden subir a producción.

## Rama de componentes

Se creará una rama especifica para cada componente de cada sistema desarrollado. La nomenclatura de estas ramas será la siguiente: *Sistema_Componente*. (Respetando las mayúsculas).

## Rama de funcionalidad

Se creará una rama especifica para cada funcionalidad perteneciente a un componente de cada sistema desarrollado. La nomenclatura será *nombre_funcionalidad_sistema*. (Respetando las minúsculas)

## Croquis de las ramas 

>[!Note]
> Este diagrama no refleja al pie de la letra la iteración 1 (nos hemos dado cuenta a partir de la iteración 2)

![Grafo](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/114398060/ee97c5cd-63d8-42ea-872d-6002c7cbd7c5)

Para verlo mejor, pinchar en *abrir en una nueva pestaña*

# 3. Componentes del sistema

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

Los componentes podrán tener distintas versiones.

# 4. Versiones

Para nuestra configuración de versiones vamos a seguir la estructura común de "Major.minor.patch".Donde comenzaremos con la versión 0.0.0, cuando alcancemos una versión que sea estable será la versión 1.0.0. Incrementando en 1 la unidad minor en cada iteración según vayamos agregando nuevas funcionalidades que sean compatibles con la versión anterior.
Es decir cuando finalizamos una interacción aumentamos la unidad minor y restablecemos patch a 0.


Por lo que las versiones del sistema por iteración serán las siguientes:


1. **Iteración 1:** (Iniciar sesión GF1) v0.0.0 → v0.1.0

En la iteración 1 agregamos la funcionalidad de login `CD1` y autenticar `CD2` ambos componentes pertenecientes al **GF1**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.1.X, en la que esas correcciones de errores de X se realizarían en el "testing”. 


2. **Iteración 2:** (Abrir evento) v0.1.0 → v0.2.0

En la iteración 2 agregamos la funcionalidad de abrir evento `CD4`. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.2.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

3. **Iteración 3:** (Gestionar eventos) v0.2.0 → v0.3.0

En la iteración 3 agregamos la funcionalidad de Gestionar eventos `CD3`. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.3.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

4. **Iteración 4:** (Asignación persona a curso GF6) v0.3.0 → v0.4.0

En la iteración 4 agregamos la funcionalidad de Asignar persona curso (parte del cliente) `CD9` y Asignar persona curso (parte del servidor) `CD20` ambos pertenecientes al **GF6**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.4.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

5. **Iteración 5:** (Certificados de asistencia GF9) v0.4.0 → v0.5.0

En la iteración 5 agregamos la funcionalidad de Solicitar certificado de asistencia `CD13` y Enviar certificado al alumno `CD16` ambos pertenecientes al **GF9**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.5.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

A partir de esta iteración, es decir en la versión v0.5.0 podremos hacer el primer release que contiene la línea base del proyecto por lo que en esa release tendremos una primera visión del proyecto, algo mínimo que es funcional aunque no contenga las demás funcionalidades que implementaremos mas adelante.

6. **Iteración 6:** (Confirmación asistencia GF10) v0.5.0 → v0.6.0

En la iteración 6 agregamos la funcionalidad Confirmación de asistencia (QR, num, bluetooth) `CD14` , Generar código QR `CD23` y Registrar asistencia de usuarios `CD24` ambos pertenecientes al **GF10**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.6.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

7. **Iteración 7:** (Generación de certificados  GF2) v0.6.0 → v0.7.0

En la iteración 7 agregamos la funcionalidad de Solicitar certificado de asistencia `CD5` y Generar certificado firmado `CD15` ambos pertenecientes al **GF2**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.7.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

8. **Iteración 8:** (Generar encuesta de calidad GF3) v0.7.0 → v0.8.0

En la iteración 8 agregamos la funcionalidad de Solicitar encuesta de calidad `CD6` y Generar encuesta `CD17` ambos pertenecientes al **GF3**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.8.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

9. **Iteración 9:** (Consultas GF5) v0.8.0 → v0.9.0

En la iteración 9 agregamos la funcionalidad de Solicitar encuesta de calidad `CD8` y Generar encuesta `CD19` ambos pertenecientes al **GF5**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.9.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

10. **Iteración 10:** (Petición de informes GF7) v0.9.0 → v0.10.0

En la iteración 10 agregamos la funcionalidad de Solicitar informes `CD10` y Generar informes `CD21` ambos pertenecientes al **GF7**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.10.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

11. **Iteración 11:** (Calendario eventos GF8) v0.10.0 → v0.11.0

En la iteración 11 agregamos la funcionalidad de Gestionar calendarios eventos `CD11` y Actualizar  `CD22` ambos pertenecientes al **GF8**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.11.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

12. **Iteración 12:** (Consultar eventos disponibles) v0.11.0 → v0.12.0

En la iteración 12 agregamos la funcionalidad de Consultar eventos disponibles `CD12`. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.12.X, en la que esas correcciones de errores de X se realizarían en el "testing”.

13. **Iteración 13:** (Gestionar encuesta calidad GF14) v0.12.0 → v0.13.0

En la iteración 13 agregamos la funcionalidad de Gestionar encuesta de calidad `CD7` y Gestionar encuesta  `CD18` ambos pertenecientes al **GF14**. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.13.X, en la que esas correcciones de errores de X se realizarían en el "testing”.


14. **Versión alpha:** v0.13.0 → v.1.0.0-alpha
 
La fase alfa del desarrollo debe incorporar todas las funciones del sistema, aunque es posible que presente ciertos errores y fallos. En caso de ser necesario corregir algún error durante esta etapa, se lanzarán las versiones v.1.0.0-alpha.X, donde X indica un número asociado a la corrección correspondiente de los errores.

15. **Versión beta:** v.1.0.0-alpha → v.1.0.0-beta
 
La fase beta del desarrollo ha de incorporar todas las funciones de los sistemas y mantenerse libre de errores y fallos. No obstante, en caso de encontrar un nuevo fallo imprevisto, el versionado seguirá el mismo modelo que en las versiones anteriores.

16. **Versión final:** v.1.0.0-beta → v.1.0.0

Después de haber concluido con la versión beta, el sistema esta listo para ser entregado al cliente y es capaz de ser mantenible por el equipo de desarrollo así como es capaz de incorporar nuevas funcionalidades que el cliente desee. 


# 5. Versiones de los archivos VPP
Para hacer el versionado de los archivos .vpp, hemos decidido continuar con la "Semantic Versioning", pero de una manera un tanto diferente.
* El **Major** representa la interacción en la que estamos haciendo modificaciones del archivo .vpp
* El **Minor** tendrá dos posibles valores, los cuales serán 1 o 2, en los que cada uno representan que se están implementando un diagrama de análisis o de diseño respectivamente.
* El **Patch** no varia, se usara para indicar cualquier error que hemos corregido en el archivo.
* Cabe destacar que la versión 0.0.0 del archivo .vpp, corresponde con los diagramas de los diferentes casos de uso.

Además, en *Diseño* se ha estructurado el proyecto de la siguiente manera:

```
Design Model/
|-- Sistema/
|   |-- Componente/
|   |   |-- Funcionalidad/
|   |   |   |-- Diagramas de clases 
|   |   |-- Sistema_Domain/
|   |   |   |-- Todas las clases pertenecientes al dominio del sistema
|   |   |-- Sistema_Persistence/
|   |   |   |-- Todas las clases pertenecientes a la persistencia del sistema
|   |   |-- Sistema_Presentacion/
|   |   |   |-- Todas las clases pertenecientes a la presentacion del sistema
```


# 6. Calendario de la planificación

<img width="932" alt="Calendario Planificacion" src="https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/134279611/6e631c5d-921f-4127-965f-32dd6c093151">