La iteración 1 corresponde al **GF1** que son los **CDU1** y **CDU2** (login y autenticar respectivamente) y cumple los requisitos funcionales `RF.U.01`, `RF.S.01`. El usuario hace login con sus credenciales, el sistema las comprueba autenticándolo y si son correctas se inicializa el entorno de la aplicación.  

# 1. REQUISITOS
Hecho por Juan Córdoba y David Muñoz (4 de Diciembre)  

En esta fase de requisitos tenemos un sistema en el cual el usuario se registra o hace un login y otro en el que el sistema verifica sus credenciales. 
Como este grupo funcional es común para todos los usuarios entonces los 3 tipos de usuarios podrán **Iniciar Sesión**. 

Existen 3 tipos de usuario al iniciar sesión:  
* Organizadores de evento
* Asistentes de eventos
* Gestores de evento


Cuyos escenarios son:
![Escenario Principal](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/c65dddd0-2138-4b65-905b-e4790613e7ca)
![Escenario Alternativo](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/e25cdd5c-d638-4ff6-8c13-4855b5abed8e)



Luego por parte del Servidor:
* Autentica
![Escenario Principal](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/67baa444-55cc-4272-a93f-9d285a5b42c5)
![Escenario Alternativo](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/155295b9-072b-4e0b-9d5c-71a64680c73d)



# 2. ANÁLISIS  
Hecho por Juan Córdoba y David Muñoz (4 de Diciembre)  

Hemos realizado un diagrama de clases de análisis de manera estática:
![Diagrama de análisis](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/146016387/6a5a6b82-598e-4f8d-b60f-c4c7ef117fdd)

# 3. DISEÑO
Hecho por Antonio Gómez, Alejandro Gijón y Alberto Córdoba (4 de Diciembre)

Hemos realizado el diagrama de clases de diseño de cada uno de los sistemas implicados de la funcionalidad de **Iniciar Sesión**.

En este caso, la funcionalidad del lado del cliente, afecta a todos los tipos de usuario que existen, es decir, a `Organizador de eventos`, `Gestor de eventos` y `Asistente de eventos`, por lo que hemos decidido incorporar esta funcionalidad en el sistema de `Usuario`, que será común a todos.

El diagrama realizado es el siguiente para todos los usuarios (Organizador, Gestor y Asistente): 
</br>

![Inicio_Sesion_User](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/114398060/16e09d09-bc03-47c9-b680-ec30362dbb2d)

El diagrama realizado del sistema del servidor es el siguiente:


![Inicio_Sesion_Server](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/114398060/d62961cc-7c6a-4845-9c9b-013c184dad70)

### Factores a tener en cuenta

Se ha tomado la decisión de utilizar la persistencia de esta funcionalidad tanto en el lado del servidor como en la del cliente. Las razones de la persistencia en el lado del servidor son obvias. Sin embargo, hemos decidido extenderla en el cliente también, ya que, un aspecto que podría mejorar la experiencia de usuario al utilizar nuestra aplicación, sería recomendar las credenciales anteriormente introducidas con el fin de ahorrar tiempo, por lo que la persistencia en este caso tendría sentido.

Además, se ha utilizado una interfaz (no gráfica) en la capa de presentación del servidor para que pueda servir de conexión entre sistemas.