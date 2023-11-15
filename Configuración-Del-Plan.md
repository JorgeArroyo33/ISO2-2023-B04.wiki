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

En este apartado, se describirá la estructura de ramas propuesta para nuestro proyecto basada en el desarrollo iterativo e incremental propio del Proceso Unificado de Desarrollo (PUD). Se utilizarán cuatro tipo de ramas: `main`, ramas de iteración, `documentacion` y `master`.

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

## Rama *documentacion*

Esta rama estará destinada al almacenamiento de la documentación del proyecto. En esta rama se agregarán todos los archivos generados por Visual Paradigm generados en la etapa de *Requisitos*, *Análisis* y *Diseño* de cada iteración. 

Para la creación de esta rama, se utilizarán los pasos comentados anteriormente.

## Rama *master*

La rama `master` se concibe como la rama de producción, donde se encuentra el código que está listo para ser desplegado en un entorno de producción. En esta rama se encontrarán las versiones de nuestro producto que se pueden subir a producción.


# 3. Versiones

Para nuestra configuración de versiones vamos a seguir la estructura común de "Major.minor.patch".Donde comenzaremos con la versión 0.0.0, cuando alcancemos una versión que sea estable será la versión 1.0.0. Incrementando en 1 la unidad minor en cada iteración según vayamos agregando nuevas funcionalidades que sean compatibles con la versión anterior.
Es decir cuando finalizamos una interacción aumentamos la unidad minor y restablecemos patch a 0.


Por lo que las versiones del sistema por iteración serán las siguientes:

1. **Iteración 1:** (Inicio de sesión) v0.0.0 → v0.0.1

En la iteración 1 agregamos la funcionalidad de login y autenticar. Como resultado, aumentamos el menor en 1 unidad. Teniendo en cuenta que podemos tener errores en la implementación, esto podría llevar a la versión del sistema v.0.1.X, en la que esas correcciones de errores de X se realizarían en la rama “it1-testing”. 


2. **Iteración 2:** 


2. **Iteración 2:** 







