##  1. Grupos de trabajo

Nuestro equipo de trabajo se dividió en 3 subgrupos donde cada subgrupo realizara una tarea distinta para avanzar de manera paralela, estas tareas irán cambiando según las tareas que asignemos a cada uno, además, los miembros de estos subgrupos los iremos cambiando para así experimentar el trabajo con distintas personas en el mismo trabajo, aunque como división principal que será la mas utilizada por el equipo será:
* Sergio Cornejo y Jorge Arroyo: Implementación y Test.
* Alberto Córdoba y Alejandro Gijón: Diseño.
* Antonio Gómez, Juan Córdoba y David Muñoz: Requisitos y Análisis.  

Para organizar nuestro proyecto decidimos asignar lo siguiente a los diferentes roles:

* Secretario : Encargado de la documentación.
* Jefe de proyecto : Encargado de tomar las decisiones del proyecto en caso de duda.
* Aunque en ocasiones especiales donde necesitamos los puntos de vista del equipo entero nos reunimos para tomar decisiones conjuntas 

## 2. Requisitos Funcionales

Se han distinguido 4 sistemas distintos según los roles que puede tomar cada usuario o servidor dentro de la aplicación. Estos sistemas son:

#### Organizadores de eventos (O):
Los organizadores de eventos pueden organizar tanto eventos docentes como informativos o divulgativos. En la especificación de los requisitos, aquellos que contengan una estructura similar a `RF.O.X`, se referirán a este tipo de usuario.

#### Gestores de evento (GE):
Los gestores de eventos se encargarán de gestionar estos. En la especificación de los requisitos, aquellos que contengan una estructura similar a `RF.GE.X`, se referirán a este tipo de usuario.

#### Asistentes de eventos (AE):
Los asistentes de eventos asistirán a los distintos tipos de eventos organizados. En la especificación de los requisitos, aquellos que contengan una estructura similar a `RF.AE.X`, se referirán a este tipo de usuario.

#### Servidor (S):
Al tratarse de una aplicación cliente-servidor, se deberán definir y especificar los requisitos necesarios del servidor para que la aplicación funcione correctamente. En la especificación de los requisitos, aquellos que contengan una estructura similar a `RF.S.X`, se referirán al servidor.

Para cada uno de los diferentes actores, hemos distinguido diferentes casos de uso, los cuáles están mapeados en el apartado de cada actor. 
Al final se encontrará el mapeado con los grupos funcionales, que relaciona los casos de uso de cada actor con el sistema.

### 2.1. Explicación de los Requisitos

#### **Requisitos funcionales de todos los usuarios:**

* `RF.U.01`: Login. Proceso de identificación en el que se necesitarán unas credenciales válidas. Servirá para distinguir a los distintos tipos de usuarios.

* `RF.U.02`: Autenticar. Proceso de validación por parte del servidor en el que se comprueba que las credenciales del usuario sean correctas.  

##### Mapeado U:  
| RF#    | CDU  | Prioridad | Iteración | Definición |
|--------|------|-----------|-----------|------------|
| RF.U.01| CDU1 |  1          |    1        | Login      |
| RF.U.02| CDU2 |  1         |   1        | Autenticar      |


#### **Requisitos funcionales de los organizadores de evento (y los de sistema que sean necesarios):**

* `RF.O.01`: Gestionar evento. Permite a los organizadores añadir, editar, borrar y mostrar información sobre los horarios de sus eventos.

* `RF.O.02`: Abrir evento. Permite a los organizadores abrir un evento (se les dará la posibilidad de hacerlo presencial u online). En caso de ser un evento presencial, se dará la opción de geolocalizarlo y se permitirá abrir una conexión Bluetooth para realizar el registro. Por el contrario, si es online, se generará un código QR que se comunicará a los alumnos.

* `RF.O.03`: Solicitar generación de certificados al servidor. Se solicitará al sistema la creación de los certificados de asistencia de los alumnos.

* `RF.S.02`: Generar certificado. El sistema generará el certificado solicitado por el organizador.

* `RF.O.04`: Firmar digitalmente certificado. Teniendo ya el certificado generado por el sistema, el organizador podrá firmarlo.

* `RF.S.03`: Enviar certificado al alumno por correo electrónico. Una vez generado el documento firmado, se le enviará al alumno vía mail.

* `RF.S.04`: Almacenar certificado. La aplicación contará con un apartado en el que se podrán visualizar los certificados pasados (podrán verlos tanto los organizadores como los alumnos).

* `RF.O.05`: Solicitar encuesta de calidad al servidor. Se le dará la opción al organizador de solicitar encuestas de calidad que se les enviarán a los asistentes para recibir feedback sobre su evento.

* `RF.S.05`: Generar encuesta de calidad y lanzarla. El servidor generará la encuesta y se la enviará al organizador.

* `RF.O.06`: Gestionar encuesta de calidad. El organizador podrá gestionar su encuesta (mandarla al alumnado, ver los resultados…).

* `RF.S.06`: Gestionar encuesta de calidad. Cuando el organizador quiera mandar la encuesta al alumnado, solicitará al servidor hacerlo.

* `RF.O.07`: Gestionar consulta. El organizador podrá realizar consultas parametrizables (según alumnos, fechas…). Podrá realizar diferentes tipos de listados (alumnos que han asistido a un determinado evento, listar todos los eventos a los que ha asistido un determinado alumno, eventos que ha organizado, media de asistentes a un determinado evento, consultar la falta de asistencias de un determinado alumno a los diferentes tipos de eventos y consultar el grado de satisfacción de los asistentes con un determinado evento).

* `RF.S.07`: Devolver/retornar resultados consultas.  

##### Mapeado O:

| RF#    | CDU   | Prioridad | Iteración | Definición                    |
|--------|-------|-----------|-----------|-------------------------------|
| RF.O.01| CDU3  |   3        |   3        | Gestionar eventos             |           
| RF.O.02| CDU4  |  2         |   2       | Abrir eventos                 |
| RF.O.03| CDU5  |     4      |  4        | Solicitar generación de certificados| 
| RF.O.04| CDU5  |     4      |    4       | Firmar digitalmente certificados |
| RF.O.05| CDU6  |      5     |    5       | Solicitar encuesta de calidad | 
| RF.O.06| CDU7  |       6    |      6     | Gestionar encuesta de calidad | 
| RF.O.07| CDU8  |     7      |     7      | Gestionar consulta           | 


#### **Requisitos funcionales de los gestores de evento (y los de sistema que sean necesarios):**

* `RF.GE.01`: Asignar persona a curso. El gestor del evento podrá asignar a alumnos y profesores a un determinado curso.

* `RF.S.08`: Asignar persona a curso. El servidor asignará a los alumnos y profesores solicitados por el gestor.

* `RF.GE.02`: Solicitar informes. El gestor podrá solicitar informes al sistema de una determinada actividad (organizativa, asistencial o encuesta de calidad).

* `RF.S.09`: Generar informes de los distintos tipos. El sistema generará el tipo de informe que haya solicitado el gestor.  

##### Mapeado GE:
| RF#     | CDU   | Prioridad | Iteración | Definición              |
|---------|-------|-----------|-----------|------------------------|
| RF.GE.01| CDU9  |     8      | 8          | Asignar persona a curso|
| RF.GE.02| CDU10 |     9      | 9          | Solicitar informes     |


#### **Requisitos funcionales de los asistentes de evento (y los de sistema que sean necesarios):**

* `RF.AE.01`: Gestionar calendario eventos (añadir, borrar). Los asistentes podrán gestionar su calendario de eventos: consultándolos, añadiendo eventos o borrando eventos existentes.

* `RF.S.10`: Actualizar calendario personal y alarmas. El sistema deberá actualizar el calendario personal cuando el asistente desee hacerlo y crear las alarmas correspondientes.

* `RF.AE.02`: Consultar eventos disponibles (considerar supuesto: según la agenda/calendario).

* `RF.AE.03`: Solicitar certificado de asistencia. El asistente podrá solicitar su certificado de asistencia.

* `RF.AE.04`: Confirmación de llegada del certificado. Una vez el asistente haya recibido su certificado, este deberá poder confirmar su correcta llegada.

* `RF.S.11`: Confirmación de la llegada correcta del certificado. El sistema confirmará de vuelta, cerrando así el proceso de solicitud del certificado de asistencia.  

##### Mapeado AE:

| RF#     | CDU   | Prioridad | Iteración | Definición                              |
|---------|-------|-----------|-----------|----------------------------------------|
| RF.AE.01| CDU11 |      10     |   10        | Gestionar calendario eventos            |
| RF.AE.02| CDU12 |      11     |   11        | Consultar eventos disponibles            |
| RF.AE.03| CDU13 |      13     |   13        | Solicitar certificados de asistencia    |
| RF.AE.04| CDU13 |      13     |   13        | Confirmación de llegada del certificado |
| RF.AE.05| CDU14 |      12     |   12        | Confirmación de asistencia (QR, num, bluetooth) |  


#### Mapeado de los requisitos funcionales del sistema (enlaces a los diferentes actores):

| RF#     | CDU   | Prioridad | Iteración | Definición                                    |
|---------|-------|-----------|-----------|----------------------------------------------|
| RF.S.01 | CDU2  |   1        |   1        | [Autenticar](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-todos-los-usuarios)                                    |
| RF.S.02 | CDU15 |   4        |   4        | [Generar certificado firmado ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                  |
| RF.S.03 | CDU16 |   13        |  13         | [Enviar certificado a alumno ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                  |
| RF.S.04 | CDU16 |   13        |  13         | [Almacenar certificado ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                         |
| RF.S.05 | CDU17 |   5        |   5        | [Generar encuesta ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                             |
| RF.S.06 | CDU18 |   6        |   6        | [Gestionar encuesta  ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                          |
| RF.S.07 | CDU19 |   7        |   7        | [Devolver resultado consultas](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                  |
| RF.S.08 | CDU20 |  8         |  8         | [Asignar persona a curso](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-gestores-de-evento-y-los-de-sistema-que-sean-necesarios)                       |
| RF.S.09 | CDU21 |  9         |  9         | [Generar informes  ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-gestores-de-evento-y-los-de-sistema-que-sean-necesarios)                            |
| RF.S.10 | CDU22 |  10        | 10         | [Actualizar calendario personal](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-asistentes-de-evento-y-los-de-sistema-que-sean-necesarios)                |
| RF.S.11 | CDU16 |  13        | 13          | [Confirmación de llegada correcta (ACK) ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-asistentes-de-evento-y-los-de-sistema-que-sean-necesarios)      |
| RF.S.12 | CDU23 |   12        |  12         | Generar código QR                             |
| RF.S.13 | CDU24 |   12        |  12         | Registrar asistencia de usuarios             |

#### Mapeado de los casos de uso (CDU) en grupos funcionales (GF):  

| GF#  | CDU               | Definición                        |
|------|-------------------|----------------------------------|
| GF1  | CDU1, CDU2        | Iniciar Sesión                    |
| GF2  | CDU5, CDU15       | Generar Certificados              |
| GF3  | CDU6, CDU17       | Generar encuestas de calidad      |
| GF4  | CDU7, CDU18       | Gestión de encuestas de calidad   |
| GF5  | CDU8, CDU19       | Consultas                         |
| GF6  | CDU9, CDU20       | Asignación persona a curso        |
| GF7  | CDU10, CDU21      | Petición de informes              |
| GF8  | CDU11, CDU22      | Calendario eventos                |
| GF9  | CDU13, CDU16      | Certificados de asistencia        |
| GF10 | CDU23, CDU14, CDU24 | Registro de asistencia           |


##  3. Diagrama de casos de uso

## 4. Consideraciones importantes

## 5. Estimación de tiempo 

Para la estimación de tiempo nos hemos basado en experiencias de proyectos anteriores y teniendo en cuenta que estamos trabajando en grupos de mas de una persona, hemos supuesto que la duración de cada iteración será menor. Vamos a planificar las estimaciones de tiempo para los distintos sistemas:


[usuarios:](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-todos-los-usuarios)

| Iteración  | GF    | Rf             | CDU             |  Definición                       | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|------------|-------|------------------|---------------|-----------------------------------|------------|----------|--------|----------------|---------|
| It1        |GF1    | RF.U.01  RF.U.02 | CD1 CD2       | Login y autenticar                |     1      |    1     |   2    |         3      |    1    |



[Organizadores de eventos (O):](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#organizadores-de-eventos-o)

| Iteración  | GF    | Rf             | CDU             |  Definición                       | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|------------|-------|----------------|-----------------|-----------------------------------|------------|----------|--------|----------------|---------|
| It2        |       | RF.O.02        | CD4             | Abrir evento                      |     1      |    2     |   2    |       3        |    1    |
| It3        |       | RF.O.01        | CD3        | Gestionar eventos                      |     2      |    3     |   3    |       4        |    2    |
| It4        |GF2    | RF.O.03,RF.O.04| CD5    | Solicitar y firmar certificados            |     1      |    1     |   2    |       3        |    1    |
| It5        |GF3    | RF.O.05     | CD6       | Solicitar encuesta calidad                 |     1      |    1     |   2    |       3        |    1    |
| It6        |GF4    | RF.O.06     | CD7       | Gestionar encuesta calidad                 |     1      |    1     |   2    |       4        |    1    |
| It7        |GF5    | RF.O.07     | CD8       | Gestionar Consulta                         |     2      |    2     |   4    |       3        |    2    |

[Gestores de evento (GE):](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#gestores-de-evento-ge)

| Iteración  | GF    | Rf             | CDU             |  Definición                       | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|------------|-------|----------------|-----------------|-----------------------------------|------------|----------|--------|----------------|---------|
| It8        |GF6    | RF.GE.01       | CD9             | Asignar persona curso             |     1      |    1     |   1    |       2        |    1    |
| It9        |GF7    | RF.GE.02       | CD10            | Solicitar informes                |     1      |    1     |   1    |       1        |    1    |


[Asistentes de eventos (AE):](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#asistentes-de-eventos-ae)

| Iteración  | GF    | Rf             | CDU             |  Definición                       | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|------------|-------|----------------|-----------------|-----------------------------------|------------|----------|--------|----------------|---------|
| It10       |GF8    | RF.AE.01       | CD11            | Gestionar calendario eventos      |     2      |    2     |   3    |       4        |    2    |
| It11       |       | RF.AE.02       | CD12       | Consultar eventos disponibles          |     1      |    1     |   2    |       2        |    1    |
| It12       |GF10   | RF.AE.05     | CD14       | Confirmación asistencia                  |     1      |    1     |   2    |       3        |    1    |
| It13       |GF9    | RF.AE.03,RF.AE.04| CD13  | Solicitar certificado asistencia (ACK)    |     1      |    1     |   1    |       2        |    1    |


[Servidor (S):](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#servidor-s)


| Iteración  | GF    | Rf             | CDU             |  Definición                       | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|------------|-------|----------------|-----------------|-----------------------------------|------------|----------|--------|----------------|---------|
| It1        |GF1    | RF.S.01      | CD2            | Autenticar                           |     1      |    1     |   2    |       3        |    1    |
| It4        |GF2    | RF.S.02      | CD15       | Generar certificado firmado              |     1      |    1     |   2    |       3        |    1    |
| It5        |GF3    | RF.S.05      | CD17       | Generar Encuesta                         |     2      |    1     |   3    |       2        |    1    |
| It6        |GF4    | RF.S.06      | CD18       | Gestionar encuesta                       |     2      |    2     |   3    |       4        |    2    |
| It7        |GF5    | RF.S.07      | CD19       | Devolver resultado consulta              |     1      |    1     |   2    |       2        |    2    |
| It8        |GF6    | RF.S.08      | CD20       | Asignar persona a curso                  |     1      |    2     |   1    |       3        |    2    |
| It9        |GF7    | RF.S.09      | CD21       | Generar informes                         |     2      |    3     |   4    |       4        |    2    |
| It10       |GF8    | RF.S.10      | CD22       | Actualizar calendario personal           |     2      |    1     |   3    |       3        |    2    |
| It12       |GF10   | RF.S.12 RF.S.13    | CD23 CD24   | Generar QR y registrar asistencia |     3      |    4     |   2    |       3        |    3    |
| It13       |GF9    | RF.S.03 RF.S.04 RF.S.11   | CD16 | Enviar almacenar y confirmar certificado|    3 |    4     |   5    |       6        |    3    |      





