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

En este apartado, se describirá la estructura de ramas propuesta para nuestro proyecto basada en el desarrollo iterativo e incremental propio del Proceso Unificado de Desarrollo (PUD). Se utilizarán cuatro tipo de ramas: `main`, ramas de iteración, ramas de testing, `documentacion` y `master`.

## Rama *main*

La rama `main` será la rama principal y base del proyecto. En ella, se encontrará el código correspondiente a cada iteración del desarrollo a medida de que se vayan completando. Cada iteración se integrará en esta rama con el fin de que al final del proyecto, esta rama almacene todo el código generado.
Si hacemos una analogía con *Git Flow*, sería la rama *develop*.

## Ramas de iteración

Para cada iteración, se creará una nueva rama a partir de la rama `main`. 

Además, para documentar mejor el trabajo realizado por cada iteración, el código de estas iteraciones no será acumulativo, es decir, por ejemplo, la iteración 2 no contendrá el código realizado en la iteración 1, sino que cada rama tendrá el código generado en dicha iteración. Debido a esto, como las ramas de iteración se crearán a partir de la rama `main`, para evitar estar borrando el código de iteraciones anteriores, la creación de ramas se realizará de la siguiente forma:

1. Obtención del commit base de la rama `main`: Situados en la rama `main` ejecutamos el siguiente comando.
``` bash
git log
```

2. Creación de la nueva rama: Copiamos el hash del commit base anteriormente obtenido y utizamos el siguiente comando.
``` bash
git branch nombre-nueva-rama <hash-del-commit>
``` 

3. Cambio a la nueva rama: Nos cambiamos a la nueva rama y la publicamos.
```bash
git checkout nombre-nueva-rama
```
## Ramas de testing

Cada rama de iteración tendrá asociada una rama de *testing*. El objetivo de estas ramas, será corregir los posibles bugs que vayan surgiendo durante la fase de implementación de cada una de las iteraciones.

En estas ramas se realizarán las pruebas unitarias correspondientes, que nos servirán para comprobar el funcionamiento de aquellos fragmentos de código generados en cada una de las iteraciones.

## Rama *documentacion*

Esta rama estará destinada al almacenamiento de la documentación del proyecto. En esta rama se agregarán todos los archivos generados por Visual Paradigm generados en la etapa de *Requisitos*, *Análisis* y *Diseño* de cada iteración. 

Para la creación de esta rama, se utilizarán los pasos comentados anteriormente.

## Rama *master*

La rama `master` se concibe como la rama de producción, donde se encuentra el código que está listo para ser desplegado en un entorno de producción. En esta rama se encontrarán las versiones de nuestro producto que se pueden subir a producción.


# 3. Versiones

Para nuestra configuración de versiones vamos a seguir la estructura común de "Major.minor.patch".Donde comenzaremos con la versión 0.0.0, cuando alcancemos una versión que sea estable será la versión 1.0.0. Incrementando en 1 la unidad minor en cada iteración según vayamos agregando nuevas funcionalidades que sean compatibles con la versión anterior.
Es decir cuando finalizamos una interacción aumentamos la unidad minor y restablecemos patch a 0.


Por lo que las versiones del sistema por iteración serán las siguientes:


1. **Iteración 1:** (Login y autenticar) v0.0.0 → v0.2.0

En la iteración 1 agregamos la funcionalidad de login y autenticar. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.1.X, en la que esas correcciones de errores de X se realizarían en la rama “it1-testing”. 


2. **Iteración 2:** (Abrir evento) v0.2.0 → v0.2.0

En la iteración 2 agregamos la funcionalidad de abrir evento. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.2.X, en la que esas correcciones de errores de X se realizarían en la rama “it2-testing”. 

3. **Iteración 3:** (Gestionar eventos) v0.3.0 → v0.3.0

En la iteración 3 agregamos la funcionalidad de Gestionar eventos. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.3.X, en la que esas correcciones de errores de X se realizarían en la rama “it3-testing”.

4. **Iteración 4:** (Asignar persona curso) v0.3.0 → v0.4.0

En la iteración 4 agregamos la funcionalidad de Asignar persona curso. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.4.X, en la que esas correcciones de errores de X se realizarían en la rama “it4-testing”.

5. **Iteración 5:** (Solicitar certificado asistencia) v0.4.0 → v0.5.0

En la iteración 5 agregamos la funcionalidad de Solicitar certificado asistencia. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.5.X, en la que esas correcciones de errores de X se realizarían en la rama “it5-testing”.

6. **Iteración 6:** (Confirmación asistencia) v0.5.0 → v0.6.0

En la iteración 6 agregamos la funcionalidad de Confirmación asistencia. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.6.X, en la que esas correcciones de errores de X se realizarían en la rama “it6-testing”.

7. **Iteración 7:** (Solicitar y firmar certificados) v0.6.0 → v0.7.0

En la iteración 7 agregamos la funcionalidad de Solicitar y firmar certificados. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.7.X, en la que esas correcciones de errores de X se realizarían en la rama “it7-testing”.

8. **Iteración 8:** (Encuesta calidad) v0.7.0 → v0.8.0

En la iteración 8 agregamos la funcionalidad de Encuesta calidad. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.8.X, en la que esas correcciones de errores de X se realizarían en la rama “it8-testing”.

9. **Iteración 9:** (Gestionar Consulta) v0.8.0 → v0.9.0

En la iteración 9 agregamos la funcionalidad de Gestionar Consulta. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.9.X, en la que esas correcciones de errores de X se realizarían en la rama “it9-testing”.

10. **Iteración 10:** (informes) v0.9.0 → v0.10.0

En la iteración 10 agregamos la funcionalidad de informes. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.10.X, en la que esas correcciones de errores de X se realizarían en la rama “it10-testing”.

11. **Iteración 11:** (Gestionar calendario eventos) v0.10.0 → v0.11.0

En la iteración 11 agregamos la funcionalidad de Gestionar calendario eventos. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.11.X, en la que esas correcciones de errores de X se realizarían en la rama “it11-testing”.

12. **Iteración 12:** (Consultar eventos disponibles) v0.11.0 → v0.12.0

En la iteración 12 agregamos la funcionalidad de Consultar eventos disponibles. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.12.X, en la que esas correcciones de errores de X se realizarían en la rama “it12-testing”.

13. **Iteración 13:** (Gestionar encuesta calidad) v0.12.0 → v0.13.0

En la iteración 13 agregamos la funcionalidad de Gestionar encuesta calidad. Como resultado, aumentamos el minor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.13.X, en la que esas correcciones de errores de X se realizarían en la rama “it13-testing”.


14. **Versión alpha:** v0.13.0 → v.1.0.0-alpha
 
La fase alfa del desarrollo debe incorporar todas las funciones del sistema, aunque es posible que presente ciertos errores y fallos. En caso de ser necesario corregir algún error durante esta etapa, se lanzarán las versiones v.1.0.0-alpha.X, donde X indica un número asociado a la corrección correspondiente de los errores.

15. **Versión beta:** v.1.0.0-alpha → v.1.0.0-beta
 
La fase beta del desarrollo ha de incorporar todas las funciones de los sistemas y mantenerse libre de errores y fallos. No obstante, en caso de encontrar un nuevo fallo imprevisto, el versionado seguirá el mismo modelo que en las versiones anteriores.

16. **Versión final:** v.1.0.0-beta → v.1.0.0

Después de haber concluido con la versión beta, el sistema esta listo para ser entregado al cliente y es capaz de ser mantenible por el equipo de desarrollo así como es capaz de incorporar nuevas funcionalidades que el cliente desee. 


# 4. Versiones de los archivos VPP
Para hacer el versionado de los archivos .vpp, hemos decidido continuar con la "Semantic Versioning", pero de una manera un tanto diferente.
* El **Major** representa la interacción en la que estamos haciendo modificaciones del archivo .vpp
* El **Minor** tendrá dos posibles valores, los cuales serán 1 o 2, en los que cada uno representan que se están implementando un diagrama de análisis o de diseño respectivamente.
* El **Patch** no varia, se usara para indicar cualquier error que hemos corregido en el archivo.
* Cabe destacar que la versión 0.0.0 del archivo .vpp, corresponde con los diagramas de los diferentes casos de uso.

