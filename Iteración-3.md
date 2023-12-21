La iteración 3 corresponde al **GF12** que contiene el **CDU3** y **CDU26** (Gestionar eventos), cumpliendo los requisitos funcionales `RF.O.01`, `RF.S.15` respectivamente. El organizador podrá añadir, editar, borrar y mostrar información sobre los horarios de sus eventos.  

# 1. REQUISITOS
Hecho por Juan Córdoba y David Muñoz (7 de Diciembre)  

Tenemos como requisito que el organizador sea capaz de gestionar sus eventos y el sistema gestione los eventos como respuesta a las peticiones del organizador.  
Al tener diferentes opciones, existen varios escenarios posibles:   

![Escenario añadir](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/056605f8-f528-498a-bb4c-411886926155)
![Escenario editar](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/c2f8de86-5a6f-4bd0-888a-e3f4f12cb1ec)
![Escenario borrar](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/d1d96d37-f7da-4e5b-b1dd-4198d7cb3f5b)
![Escenario mostrar](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/a0563a3e-b6a8-4518-ae40-3df2ef522f1d)

# 2. ANÁLISIS
Hecho por Juan Córdoba y David Muñoz (7 de Diciembre)  

Hemos realizado un diagrama de clases de análisis para el organizador y otro para el servidor:  

![Análisis O](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/8f2e7d4c-4829-4f68-9e0f-c25751316155)
![Análisis S](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/0604b2c2-cca9-457c-9ad7-fc23e6946991)

# 3. DISEÑO
Hecho por Antonio Gómez, Alejandro Gijón y Alberto Córdoba (7 de Diciembre)

Hemos realizado el diagrama de clases de diseño de cada uno de los sistemas implicados de la funcionalidad de Gestionar eventos.

El diagrama realizado para el sistema del organizador de eventos es el siguiente:

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/148860538/1dc62e2b-4a3a-4ead-b2c0-deba0775d7e2)

El diagrama realizado para el servidor es el siguiente:

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/148860538/9a68383a-2948-415f-9337-67e159644b1b)


# 4. IMPLEMENTACIÓN
Dado que el desarrollo de los diagramas se hicieron de forma errónea, la implementación se vio afectada ya que arrastró este fallo, con lo que a la hora de subir el respectivo código, en vez de subirlo al proyecto Maven asociado a las ramas de Servidor y Gestor, se subió en un único proyecto y de forma manual en vez de hacerlo directamente desde Eclipse, ya que al estar las dos partes en el mismo proyecto Maven, cuando sincronizábamos la parte del servidor, no nos dejaba sincronizar la del gestor y viceversa.

Una vez descubierto este fallo, a partir de las siguientes iteraciones se va a realizar la implementación de manera correcta.

## Aclaración a día 16/12/2023
Debido a fallos que nos estaban surgiendo con el GitHub y el Eclipse en conjunto (Sincronizar ramas, proyectos, módulos, etc) nos vimos en la obligación de borrar todo los referente al lado del servidor y volver a re subirlo para que se nos solucionasen esos fallos. Una vez hecho, los fallos quedaron solucionados y pudimos trabajar de forma correcta. 

Esto se realizó en la rama Servidor y en todo su contenido que había subido en la iteraciones 1, 2, 3, 4 y 5
