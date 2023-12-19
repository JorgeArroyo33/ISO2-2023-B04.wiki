La iteración 7 corresponde al **GF9** que contiene los **CDU13** y **CD16** (Solicitar certificado asistencia (ACK) y corresponde con los requisitos funcionales `RF.AE.03`, `RF.AE.04`, `RF.S.03` y `RF.S.11`. El asistente podrá solicitar su certificado de asistencia y una vez lo haya recibido tendrá que confirmar su correcta llegada.  

# 1. REQUISITOS
Hecho por Juan Córdoba y David Muñoz (15 de Diciembre)

Los requisitos que se cumplen son la solicitud del certificado de asistencia y la confirmación de llegada por parte del asistente del evento, por parte del servidor se cumple el envío por correo del certificado, el almacenamiento en BD y confirmar la llegada correcta al asistente.

Los escenarios posibles para solicitar el certificado:   

![solicitarCert](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/0b121532-7672-41a6-b06a-3a3c5ecf5bb5)  

![solicitarCertAlt](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/7134bff3-13ba-4743-836b-7cf8f8c8cd50)  

Para el envío por parte del servidor:  

![EnviarCertificado](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/cefc8244-e635-46f0-802d-36166bcfef55)  

Para confirmar que le ha llegado al asistente:  

![ConfirmLlegCert](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/e213f9af-73ad-42c2-8b88-67474a9e5673)  

![ConfirmLlegCertAlt](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/08a6e4c3-d8e6-4ea8-a82a-a73c5bddd016)  

Para la confirmación del servidor de que la solicitud ha sido recibida por el asistente:  

![ConfACKServido](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/3a970319-e119-4459-9d36-e42db96cd4af)  

# 2. ANÁLISIS
Hecho por Juan Córdoba y David Muñoz (15 de Diciembre)  

Hemos realizado un diagrama de clases de análisis para el asistente y otro para el servidor:  

![solicitarCertAsist](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/8a1858a4-2937-417b-ad4b-0817587c9c3d)  

![enviarCertAsist](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/af4d9a2a-6f4f-448a-8982-c4648a0f7ea4)

# 3. DISEÑO 
Hecho por Antonio Gómez, Alejandro Gijón y Alberto Córdoba. (15 de Diciembre)

Hemos realizado el diagrama de clases de diseño de cada uno de los sistemas implicados de la funcionalidad de Solicitar certificado asistencia (ACK).

El diagrama realizado para el sistema de los asistentes de eventos es el siguiente:

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/148860538/56a8ce9d-ed0c-459d-883d-57c88e5a618a)


Y para el servidor:

![image](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/148860538/e9f2a060-b69e-4671-b276-6f16df1976fb)









