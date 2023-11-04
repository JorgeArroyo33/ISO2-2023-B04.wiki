##  1. Grupos de trabajo

Nuestro equipo de trabajo se dividió en 3 subgrupos donde cada subgrupo realizara una tarea distinta para avanzar de manera paralela, estas tareas irán cambiando según las tareas que asignemos a cada uno, además, los miembros de estos subgrupos los iremos cambiando para así experimentar el trabajo con distintas personas en el mismo trabajo, aunque como división principal que será la mas utilizada por el equipo será:
* Sergio Cornejo y Jorge Arroyo: Implementación y Test.
* Alberto Córdoba y Alejandro Gijón: Diseño.
* Antonio Gómez, Juan Córdoba y David Muñoz: Requisitos y Análisis.  

Para organizar nuestro proyecto decidimos asignar lo siguiente a los diferentes roles:

* Secretario : Encargada de la documentación.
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

### 2.1. Explicación de los Requisitos

#### **Requisitos funcionales de todos los usuarios:**

* `RF.01`: Login. Proceso de identificación en el que se necesitarán unas credenciales válidas. Servirá para distinguir a los distintos tipos de usuarios.

* `RF.02`: Autenticar. Proceso de validación por parte del servidor en el que se comprueba que las credenciales del usuario sean correctas.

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

#### **Requisitos funcionales de los gestores de evento (y los de sistema que sean necesarios):**

* `RF.GE.01`: Asignar persona a curso. El gestor del evento podrá asignar a alumnos y profesores a un determinado curso.

* `RF.S.08`: Asignar persona a curso. El servidor asignará a los alumnos y profesores solicitados por el gestor.

* `RF.GE.02`: Solicitar informes. El gestor podrá solicitar informes al sistema de una determinada actividad (organizativa, asistencial o encuesta de calidad).

* `RF.S.09`: Generar informes de los distintos tipos. El sistema generará el tipo de informe que haya solicitado el gestor.

#### **Requisitos funcionales de los asistentes de evento (y los de sistema que sean necesarios):**

* `RF.AE.01`: Gestionar calendario eventos (añadir, borrar). Los asistentes podrán gestionar su calendario de eventos: consultándolos, añadiendo eventos o borrando eventos existentes.

* `RF.S.10`: Actualizar calendario personal y alarmas. El sistema deberá actualizar el calendario personal cuando el asistente desee hacerlo y crear las alarmas correspondientes.

* `RF.AE.02`: Consultar eventos disponibles (considerar supuesto: según la agenda/calendario).

* `RF.AE.03`: Solicitar certificado de asistencia. El asistente podrá solicitar su certificado de asistencia.

* `RF.AE.04`: Confirmación de llegada del certificado. Una vez el asistente haya recibido su certificado, este deberá poder confirmar su correcta llegada.

* `RF.S.11`: Confirmación de la llegada correcta del certificado. El sistema confirmará de vuelta, cerrando así el proceso de solicitud del certificado de asistencia.


##  3. Diagrama de casos de uso

## 4. Consideraciones importantes

## 5. Estimación de tiempo 