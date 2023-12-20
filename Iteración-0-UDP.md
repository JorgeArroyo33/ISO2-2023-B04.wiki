##  1. Grupos de trabajo

Nuestro equipo de trabajo se dividió en 3 subgrupos donde cada subgrupo realizara una tarea distinta para avanzar de manera paralela, estas tareas irán cambiando según las tareas que asignemos a cada uno, además, los miembros de estos subgrupos los iremos cambiando para así experimentar el trabajo con distintas personas en el mismo trabajo, aunque como división principal que será la mas utilizada por el equipo será:
* Sergio Cornejo y Jorge Arroyo: Implementación y Test.
* Alberto Córdoba, Antonio Gómez y Alejandro Gijón: Diseño.
* Juan Córdoba y David Muñoz: Requisitos y Análisis.  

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

* `RF.S.01`: Autenticar. Proceso de validación por parte del servidor en el que se comprueba que las credenciales del usuario sean correctas.  

##### Mapeado U:  
| RF#    | CDU  | Prioridad | Iteración | Definición |
|--------|------|-----------|-----------|------------|
| RF.U.01| CDU1 |  1          |    1        | Login  |



#### **Requisitos funcionales de los organizadores de evento (y los de sistema que sean necesarios):**

* `RF.O.01`: Gestionar evento. Permite a los organizadores añadir, editar, borrar y mostrar información sobre los horarios de sus eventos.

* `RF.S.14`: Gestionar evento. El servidor gestionará el evento como respuesta a las peticiones del organizador desde su propio sistema.

* `RF.O.02`: Abrir evento. Permite a los organizadores abrir un evento (se les dará la posibilidad de hacerlo presencial u online). En caso de ser un evento presencial, se dará la opción de geolocalizarlo y se permitirá abrir una conexión Bluetooth para realizar el registro. Por el contrario, si es online, se generará un código QR que se comunicará a los alumnos.

* `RF.S.13`: Abrir evento. El servidor abrirá el evento como respuesta a la petición del organizador.

* `RF.O.03`: Solicitar generación de certificados al servidor. Se solicitará al sistema la creación de los certificados de asistencia de los alumnos.

* `RF.O.04`: Se firma digitalmente. El organizador podrá firmar, para que se genere el certificado firmado.

* `RF.S.02`: Generar el certificado firmado. El sistema generará el certificado ya firmado  por el organizador.

* `RF.S.03`: Enviar certificado al alumno por correo electrónico. Una vez generado el documento firmado y el asistente haya solicitado el certificado, se se le enviará al alumno vía mail.

* `RF.O.05`: Solicitar encuesta de calidad al servidor. Se le dará la opción al organizador de solicitar encuestas de calidad que se les enviarán a los asistentes para recibir feedback sobre su evento. (Supuesto: se enviará a los alumnos vía mail).

* `RF.S.04`: Generar encuesta de calidad y lanzarla. El servidor generará la encuesta y se la enviará al organizador.

* `RF.O.06`: Gestionar encuesta de calidad. El organizador podrá gestionar su encuesta (mandarla al alumnado, ver los resultados…).

* `RF.S.05`: Gestionar encuesta de calidad. Cuando el organizador quiera mandar la encuesta al alumnado, solicitará al servidor hacerlo.

* `RF.O.07`: Gestionar consulta. El organizador podrá realizar consultas parametrizables (según alumnos, fechas…). Podrá realizar diferentes tipos de listados (alumnos que han asistido a un determinado evento, listar todos los eventos a los que ha asistido un determinado alumno, eventos que ha organizado, media de asistentes a un determinado evento, consultar la falta de asistencias de un determinado alumno a los diferentes tipos de eventos y consultar el grado de satisfacción de los asistentes con un determinado evento).

* `RF.S.06`: Devolver/retornar los resultados de las consultas de los organizadores.  

##### Mapeado O:

| RF#    | CDU   | Prioridad | Iteración  | Definición                    |
|--------|-------|-----------|------------|-------------------------------|
| RF.O.01| CDU3  |     3      |    3      | Gestionar eventos             |           
| RF.O.02| CDU4  |     2      |    2      | Abrir eventos                 |
| RF.O.03| CDU5  |     4      |    5      | Solicitar generación de certificados| 
| RF.O.04| CDU5  |     4      |    5     | Firmar digitalmente certificados |
| RF.O.05| CDU6  |     5      |    8      | Solicitar encuesta de calidad | 
| RF.O.06| CDU7  |     6      |   13       | Gestionar encuesta de calidad | 
| RF.O.07| CDU8  |     5      |   9       | Gestionar consulta           | 


#### **Requisitos funcionales de los gestores de evento (y los de sistema que sean necesarios):**

* `RF.GE.01`: Asignar persona a curso. El gestor del evento podrá asignar a alumnos y profesores a un determinado curso.

* `RF.S.07`: Asignar persona a curso. El servidor asignará a los alumnos y profesores solicitados por el gestor.

* `RF.GE.02`: Solicitar informes. El gestor podrá solicitar informes al sistema de una determinada actividad (organizativa, asistencial o encuesta de calidad).

* `RF.S.08`: Generar informes de los distintos tipos. El sistema generará el tipo de informe que haya solicitado el gestor.  

##### Mapeado GE:
| RF#     | CDU   | Prioridad | Iteración | Definición              |
|---------|-------|-----------|-----------|------------------------|
| RF.GE.01| CDU9  |     3      |    4       | Asignar persona a curso|
| RF.GE.02| CDU10 |     5      |     10      | Solicitar informes     |


#### **Requisitos funcionales de los asistentes de evento (y los de sistema que sean necesarios):**

* `RF.AE.01`: Gestionar calendario eventos (añadir, borrar). Los asistentes podrán gestionar su calendario de eventos: consultándolos, añadiendo eventos o borrando eventos existentes.

* `RF.S.09`: Actualizar calendario personal y alarmas. El sistema deberá actualizar el calendario personal cuando el asistente desee hacerlo y crear las alarmas correspondientes.

* `RF.AE.02`: Consultar eventos disponibles (considerar supuesto: según la agenda/calendario).

* `RF.S.15`: Devolver consulta de eventos disponibles de la petición del asistente de eventos

* `RF.AE.03`: Solicitar certificado de asistencia. El asistente podrá solicitar su certificado de asistencia.

* `RF.AE.04`: Confirmación de asistencia (QR, Bluetooth, Número). El asistente podrá confirmar su asistencia a través de un QR generado por el servidor, conectarse a través del bluetooth o confirmando un número.

* `RF.S.10`: Confirmación de la llegada correcta del certificado. El sistema confirmará de vuelta, cerrando así el proceso de solicitud del certificado de asistencia.

* `RF.S.11`: Generación de código QR. El sistema generará un código QR para que el usuario pueda confirmar la asistencia.

* `RF.S.12`: Registrar asistencia de usuarios. El sistema registrará a los asistentes que hayan confirmado su asistencia a través de QR, Bluetooth o confirmando un número.

* `RF.AE.05`: Valorar un determinado evento. Tras recibir por correo la encuesta de calidad emitida por el organizador, el asistente podrá realizar esta encuesta.

* `RF.S.16`: Almacenar valoración encuesta. El sistema almacenará las valoraciones emitidas por los asistentes en las encuestas de calidad.

* `RF.AE.06`: Gestionar consulta asistente. El asistente podrá realizar distintos tipos de consultas parametrizables sobre la asistencia o disponibilidad de los diferentes tipos de evento, evento, o rango de fechas. 

* `RF.S.17`: Devolver/retornar los resultados de las consultas de los organizadores.

* `RF.AE.07`: Solicitar y recoger certificados de asistencia a los diferentes tipos de eventos. El asistente tendrá la opción de solicitar un certificado por un conjunto de eventos docentes (por ejemplo, certificado de asistencia a clases).

* `RF.S.18`: Devolver certificado. El sistema devolverá los certificados solicitados por los asistentes teniendo en cuenta las restricciones marcadas por el mismo.


##### Mapeado AE:

| RF#     | CDU   | Prioridad | Iteración | Definición                              |
|---------|-------|-----------|-----------|----------------------------------------|
| RF.AE.01| CDU11 |     5     |      11     | Gestionar calendario eventos            |
| RF.AE.02| CDU12 |     5      |      12     | Consultar eventos disponibles            |
| RF.AE.03| CDU13 |    5      |     7     | Solicitar certificados de asistencia    |
| RF.AE.04| CDU14 |      4     |      6     | Confirmación de asistencia (QR, num, bluetooth) |  
| RF.AE.05| CDU28 |     7      |      14     | Valorar un determinado evento            |
| RF.AE.06| CDU29 |    7      |     15     | Gestionar consulta    |
| RF.AE.07| CDU30 |      7     |      16     | Solicitar y recoger certificados de asistencia a los diferentes tipos de eventos |  



#### Mapeado de los requisitos funcionales del sistema (enlaces a los diferentes actores):

| RF#     | CDU   | Prioridad | Iteración | Definición                                    |
|---------|-------|-----------|-----------|----------------------------------------------|
| RF.S.01 | CDU2  |    1      |     1      | [Autenticar](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-todos-los-usuarios)                                    |
| RF.S.02 | CDU15 |     4     |     5      | [Generar certificado firmado ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                  |
| RF.S.03 | CDU16 |     5    |      7    | [Enviar certificado a alumno ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0--UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                         |
| RF.S.04 | CDU17 |     5     |     8      | [Generar encuesta ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                             |
| RF.S.05 | CDU18 |     6      |    13       | [Gestionar encuesta  ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                          |
| RF.S.06 | CDU19 |      5     |    9       | [Devolver resultado consultas](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-organizadores-de-evento-y-los-de-sistema-que-sean-necesarios)                  |
| RF.S.07 | CDU20 |      3     |    4       | [Asignar persona a curso](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-gestores-de-evento-y-los-de-sistema-que-sean-necesarios)                       |
| RF.S.08 | CDU21 |     5      |     10      | [Generar informes  ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-gestores-de-evento-y-los-de-sistema-que-sean-necesarios)                            |
| RF.S.09 | CDU22 |     5     |     11     | [Actualizar calendario personal](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-asistentes-de-evento-y-los-de-sistema-que-sean-necesarios)                |
| RF.S.10 | CDU16 |     5      |     7      | [Confirmación de llegada correcta (ACK) ](https://github.com/JorgeArroyo33/ISO2-2023-B04/wiki/Iteraci%C3%B3n-0-UDP#requisitos-funcionales-de-los-asistentes-de-evento-y-los-de-sistema-que-sean-necesarios)      |
| RF.S.11 | CDU23 |     4    |      6     | Generar código QR                             |
| RF.S.12 | CDU24 |     4     |      6     | Registrar asistencia de usuarios             |
| RF.S.13 | CDU25  | 2 | 2 | Abrir evento |
| RF.S.14 | CDU26 | 3 | 3 | Gestionar evento|
| RF.S.15 | CDU27 | 5 | 12 | Consultar eventos disponibles |
| RF.S.16 | CDU31 | 7 | 14 | Almacenar resultado encuesta |
| RF.S.17 | CDU32 | 7 | 15 | Devolver/retornar los resultados de las consultas de los organizadores. |
| RF.S.18 | CDU33 | 7 | 16 | Devolver certificado |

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
| GF11 | CDU4, CDU25 | Abrir evento |
| GF12 | CDU3, CDU26 | Gestionar evento |
| GF13 | CDU12, CDU27 | Consultar eventos disponibles |
| GF14 | CDU28, CDU31 | Valorar un determinado evento |
| GF15 | CDU29, CDU32 | Gestionar consulta |
| GF16 | CDU30, CDU33 | Solicitar y recoger certificados de asistencia a los diferentes tipos de eventos |


##  3. Diagrama de casos de uso

![CDUOE](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/623b4b77-3b83-4607-b8a1-c1ad4b8bbe54)
![CDUAE](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/f5d3da15-9ed0-4246-b9a7-d6dfc14d3969)
![CDUGE](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/361aef56-13e3-4015-99f1-07723503e934)
![CDUSERVER](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/1f8fa5fa-8945-48e8-ac64-f586bc232c89)


## 4. Consideraciones importantes

## 5. Estimación de tiempo 

Para la estimación de tiempo nos hemos basado en experiencias de proyectos anteriores y teniendo en cuenta que estamos trabajando en grupos de mas de una persona, hemos supuesto que la duración de cada iteración será menor. Vamos a planificar las estimaciones de tiempo para los distintos sistemas:



| Iteración  | GF    | Rf             | CDU             |  Definición                       | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|------------|-------|------------------|---------------|-----------------------------------|------------|----------|--------|----------------|---------|
| It1        |GF1    | RF.U.01  RF.S.01 | CD1 CD2       | Login y autenticar                |     3      |    5     |   6    |         14      |    5    |
| It2        |GF11   | RF.O.02 RF.S.13        | CD4 CD25             | Abrir evento                      |     2      |    4     |   5    |       11        |    4    |
| It3        |GF12   | RF.O.01 RF.S.14     | CD3 CD26       | Gestionar eventos                      |     4      |    5     |   7    |       16        |    6    |
| It4        |GF6    | RF.GE.01 RF.S.07 | CD9 CD20       | Asignar persona curso             |     3      |    4     |   5    |       10        |    4    |
| It5       |GF2    | RF.O.03,RF.O.04 RF.S.02| CD5 CD15    | Solicitar y firmar certificados|     3      |   5     |   6    |       13        |    5    |
| It6        |GF10   | RF.AE.04 RF.S.11 RF.S.12 | CD14 CD23 CD24 | Confirmación asistencia |     3      |    5     |   6    |       14        |    5    |
| It7        |GF9    | RF.AE.03, RF.S.03 RF.S.10| CD13 CD16 | Solicitar certificado asistencia (ACK)|  3  |    4  |   5    |       11   |    4    |
| It8        |GF3    | RF.O.05 RF.S.04     | CD6  CD17    |Encuesta calidad                 |     2      |    4     |   5    |       10        |    4    |
| It9        |GF5    | RF.O.07 RF.S.06    | CD8 CD19           | Gestionar Consulta       |     4      |    5     |   7    |       18        |    6    |
| It10       |GF7    | RF.GE.02 RF.S.08| CD10  CD21    | informes                           |     3      |    4     |   5    |       12        |    4    |
| It11       |GF8    | RF.AE.01  RF.S.09 | CD11  CD22   | Gestionar calendario eventos      |     4      |    5     |   6    |       16        |    5    |
| It12       |GF13       | RF.AE.02 RF.S.15      | CD12  CDU27     | Consultar eventos disponibles          |     2      |    4     |   5    |       10        |    3    |
| It13       |GF4    | RF.O.06 RF.S.05     | CD7 CD18 | Gestionar encuesta calidad           |     3      |    4     |   5    |       10        |    3
| It14       |GF14    | RF.AE.06  RF.S.06 | CD28  CD31   | Valorar un determinado evento      |     3      |    4     |   7    |       14        |    4    
| It15       |GF15    | RF.AE.06  RF.S.06 | CD29  CD32   | Gestionar consulta asistente      |     4      |    5     |   6    |       13        |    5    
| It16       |GF16    | RF.AE.07  RF.S.16 | CD30  CD33   | Solicitar y recoger certificados de asistencia a los diferentes tipos de eventos      |     4      |    5     |   6    |       13        |    5    |


Los repartos de tareas a partir de los recursos disponibles es el siguiente:

<br/>
<img width="783" alt="285336656-95b8c823-4781-460c-bf76-385f48b8ba6d" src="https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/114398060/5e762131-ca2a-42d4-babf-72c8e009fd30">

El calendario es el siguiente:

<br/>


<img width="932" alt="285336659-ad48e762-bf66-475d-befe-4da2e65a49e6" src="https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/114398060/3362489e-ff12-4f24-aace-e677a712c9b2">




