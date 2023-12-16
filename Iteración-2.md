La iteración 2 corresponde al **GF11** que contiene los **CDU4** y **CD25** (Abrir Evento), que cumple los requisitos funcionales `RF.O.02`, `RF.S.12`. El organizador podrá abrir un evento, presencial u online, con diferentes opciones para registrar a los alumnos.  

# 1. REQUISITOS
Hecho por Juan Córdoba y David Muñoz (5 de Diciembre)  

El organizador de eventos puede abrir el evento de manera:
* **Presencial**  
Se dará la opción de geolocalizarlo.  
Se permitirá abrir una conexión Bluetooth para realizar el registro.  
* **Online**  
Se generará un QR y se comunicará a los alumnos.  

Los escenarios posibles son:  

![Escenario Principal](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/1107ec63-77b0-48de-a8af-970da3677bf4)
![Escenario Alternativo](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/a822660f-4c9c-407e-8a47-35d260d14fce)



# 2. ANÁLISIS
Hecho por Juan Córdoba y David Muñoz (5 de Diciembre)  
 
Hemos realizado un diagrama de clases de análisis de manera estática:

![CDA](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/2a4d6dfb-2c43-4313-9fa4-82b8699d3ec2) 
 
![CDU25](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/c40df384-6e79-43f5-9d57-3860bd5e970d)


Se necesita un diagrama de análisis para el organizador de eventos y otro para el servidor.


# 3. DISEÑO
Hecho por Antonio Gómez, Alejandro Gijón y Alberto Córdoba (5 de Diciembre)

Hemos realizado el diagrama de clases de diseño de cada uno de los sistemas implicados de la funcionalidad de **Abrir Evento**.

El diagrama realizado para el sistema del organizador de eventos es el siguiente: 
</br>

![Abrir_Evento_Organizador](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/114398060/36fce732-db8a-4fb2-bb5a-bd6faeedc53c)

El diagrama realizado para el servidor es el siguiente:
</br>

![Abrir_Evento_Server](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/114398060/8b0c2b79-300b-4272-a5b5-593c8139469d)

# 4. IMPLEMENTACIÓN

Dado que el desarrollo de los diagramas se hicieron de forma errónea, la implementación se vio afectada ya que arrastró este fallo, con lo que a la hora de subir el respectivo código, en vez de subirlo al proyecto Maven asociado a las ramas de Servidor y Gestor, se subió en un único proyecto y de forma manual en vez de hacerlo directamente desde Eclipse, ya que al estar las dos partes en el mismo proyecto Maven, cuando sincronizábamos la parte del servidor, no nos dejaba sincronizar la del gestor y viceversa.

Una vez descubierto este fallo, a partir de las siguientes iteraciones (No la 3, ya que en esta tambien se ha arrastrado este fallo), se va a realizar la implementación de manera correcta.

## Aclaración a día 16/12/2023
Debido a fallos que nos estaban surgiendo con el GitHub y el Eclipse en conjunto (Sincronizar ramas, proyectos, módulos, etc) nos vimos en la obligación de borrar todo los referente al lado del servidor y volver a re subirlo para que se nos solucionasen esos fallos. Una vez hecho, los fallos quedaron solucionados y pudimos trabajar de forma correcta. 

Esto se realizó en la rama Servidor y en todo su contenido que había subido en la iteraciones 1, 2, 3, 4 y 5