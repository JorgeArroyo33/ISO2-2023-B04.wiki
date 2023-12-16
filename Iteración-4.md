La iteración 4 corresponde con el **GF6** que son los **CDU9** y **CDU20** (Asignar persona a curso) y cumple con los requisitos funcionales `RF.GE.01`, `RF.S.08`, respectivamente. El gestor del evento podrá asignar a una persona, profesor o alumno, a un curso.  

# 1. REQUISITOS
Hecho por Juan Córdoba y David Muñoz (11 de Diciembre)  

Los requisitos que se cumplen son:  
- El gestor de eventos pueda asignar una persona a un curso.
- El sistema asigne a la persona solicitada al curso correspondiente.

Como escenarios posibles tenemos:  

![Principal](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/1cd5e5a2-f7bf-42be-96e9-a2ccc549a013)  

![Alternativo](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/3c3cbd98-d4de-4048-a3fe-43c67da6b7d0)

# 2. ANÁLISIS
Hecho por Juan Córdoba y David Muñoz (11 de Diciembre)  

Hemos realizado un diagrama de clases de análisis para el gestor y otro para el servidor:

![Análisis gestor](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/19b3629d-56b8-4989-82cd-0caaa8f3c188)  

![Análisis server](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/712d8f3f-478c-4c15-b201-7e6651f7a1ca)

# 3. DISEÑO
Hecho por Antonio Gómez, Alejandro Gijón y Alberto Córdoba (12 de Diciembre)

Hemos realizado el diagrama de clases de diseño de cada uno de los sistemas implicados de la funcionalidad de Asignar persona curso.

El diagrama realizado para el sistema del gestor de eventos es el siguiente:

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/72602284/a773351f-74a0-4658-b403-da8a95462056)

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/72602284/4fb99b30-5490-4731-8be3-b8311106cfed)

# 4. IMPLEMENTCIÓN
Se realizó la implementación del lado del servidor y del gestor de forma correcta subiendo el contenido de las tres capas a sus ramas correspondientes y haciendo los posteriores Pull Requets y Merge necesarios.

## Aclaración a día 16/12/2023
Debido a fallos que nos estaban surgiendo con el GitHub y el Eclipse en conjunto (Sincronizar ramas, proyectos, módulos, etc) nos vimos en la obligación de borrar todo los referente al lado del servidor y volver a re subirlo para que se nos solucionasen esos fallos. Una vez hecho, los fallos quedaron solucionados y pudimos trabajar de forma correcta. 

Esto se realizó en la rama Servidor y en todo su contenido que había subido en la iteraciones 1, 2, 3, 4 y 5