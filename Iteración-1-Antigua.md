La iteración 1 corresponde al **GF1** que son los **CDU1** y **CDU2** y cumple los requisitos funcionales `RF.U.01`, `RF.S.01`. El usuario hace login con sus credenciales, el sistema las comprueba autenticándolo y si son correctas se inicializa el entorno de la aplicación.  

# 1. REQUISITOS
Hecho por Juan Córdoba y David Muñoz (27 de Noviembre)  

En esta fase de requisitos tenemos un sistema en el cual el usuario se registra o hace un login y otro en el que el sistema verifica sus credenciales. 
Como este grupo funcional es común para todos los usuarios entonces los 3 tipos de usuarios podrán **Iniciar Sesión**. 

Existen 3 tipos de usuario al iniciar sesión:  
* Organizadores de evento
* Asistentes de eventos
* Gestores de evento

# 2. ANÁLISIS  
Hecho por Juan Córdoba y David Muñoz (27 de Noviembre)  

Hemos realizado un diagrama de clases de análisis de manera estática:
![AnalisisDiagrama](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/422fbcd9-d042-4065-8bb0-5d4134c21f9b)

# 3.DISEÑO
Hecho por Alberto Córdoba, Alejandro Gijón y Antonio Gómez (27 de Noviembre)

Para la parte de diseño hemos realizado la parte estática de un modelo de diseño con las capas de presentación, dominio y persistencia.

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/72602284/5711ef20-1f8b-4d81-97dc-77d1f8a3d5a9)
![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/72602284/ee31e9da-97a2-474b-aabe-a288c43f57da)

# 4. IMPLEMENTACIÓN
Dado que el desarrollo de los diagramas se hicieron de forma errónea, la implementación se vio afectada ya que arrastró este fallo, con lo que a la hora de subir el respectivo código, en vez de subirlo al proyecto Maven asociado a las ramas de Servidor y Gestor, se subió en un único proyecto y de forma manual en vez de hacerlo directamente desde Eclipse, ya que al estar las dos partes en el mismo proyecto Maven, cuando sincronizábamos la parte del servidor, no nos dejaba sincronizar la del gestor y viceversa.

Una vez descubierto este fallo, a partir de las siguientes iteraciones (No la 2 y la 3, ya que en estas también se ha arrastrado este fallo), se va a realizar la implementación de manera correcta.

## Aclaración a día 16/12/2023
Debido a fallos que nos estaban surgiendo con el GitHub y el Eclipse en conjunto (Sincronizar ramas, proyectos, módulos, etc) nos vimos en la obligación de borrar todo los referente al lado del servidor y volver a re subirlo para que se nos solucionasen esos fallos. Una vez hecho, los fallos quedaron solucionados y pudimos trabajar de forma correcta. 

Esto se realizó en la rama Servidor y en todo su contenido que había subido en la iteraciones 1, 2, 3, 4 y 5