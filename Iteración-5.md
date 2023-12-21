La iteración 5 corresponde con el **GF2** que son los **CDU5** y **CDU15** (Solicitar y firmar certificados) y cumple con los requisitos funcionales `RF.O.03`, `RF.O.04` y `RF.S.02`. El organizador de evento solicita la generación de certificados al servidor.

# 1. REQUISITOS
Hecho por Juan Córdoba y David Muñoz (12 de Diciembre)  

Los requisitos que se cumplen son que el organizador pueda solicitar la generación de certificados de asistencia, éste firma digitalmente para poder generar el certificado y por último el servidor genera el certificado firmado.  

Para la solicitud de generación tenemos como escenario:  

![Escenario solicitar](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/7b4b0a33-4f5c-4502-9e00-a727f9afb5ff)  

Para la firma el escenario es el siguiente:  

![Escenario firmar](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/2d7ee08b-1adc-484c-9f5c-f3a3d9a41ff9)  

# 2. ANÁLISIS
Hecho por Juan Córdoba y David Muñoz (12 de Diciembre)  

Hemos realizado un diagrama de clases de análisis para el organizador y otro para el servidor:  

![DOrganizador](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/e8d64ffc-b937-43a2-b38b-2daa710494c7)  

![DServidor](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/d56c309f-be8b-4187-851c-bdc2ba27c136)

# 3. DISEÑO
Hecho por Antonio Gómez, Alejandro Gijón y Alberto Córdoba (13 de Diciembre)

Hemos realizado el diagrama de clases de diseño de cada uno de los sistemas implicados de la funcionalidad de Solicitar y firmar certificados.

El diagrama realizado para el sistema de los organizadores de eventos es el siguiente:

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/148860538/5a5750eb-75eb-411f-a01c-f151df9a751f)


El diagrama realizado para el servidor es el siguiente:


![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/148860538/79083f44-a3d0-474b-ba59-130170953854)


# 4. IMPLEMENTACIÓN
Se realizó la implementación pero con algunas dificultades, ya que una vez mas, encontrábamos fallos a la hora de la sincronización de archivos entre el GitHub y el Eclipse que contiene los proyectos y módulos Maven correspondientes. Para intentar solucionar estos fallos se borraron archivos de la rama Server y Organizador que ya se habían subido en commits de iteraciones anteriores.
Una vez re subidos los archivos conseguimos realizar la implementacíon correspondiente a esta iteración.

## Aclaración a día 16/12/2023
Debido a fallos que nos estaban surgiendo con el GitHub y el Eclipse en conjunto (Sincronizar ramas, proyectos, módulos, etc) nos vimos en la obligación de borrar todo los referente al lado del servidor y volver a re subirlo para que se nos solucionasen esos fallos. Una vez hecho, los fallos quedaron solucionados y pudimos trabajar de forma correcta. 

Esto se realizó en la rama Servidor y en todo su contenido que había subido en la iteraciones 1, 2, 3, 4 y 5