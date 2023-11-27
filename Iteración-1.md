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