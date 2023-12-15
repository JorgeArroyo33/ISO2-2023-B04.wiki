La iteración 6 corresponde al **GF10** que son los **CDU14**, **CD23** y **CD24** (Confirmación asistencia) y cumplen los requisitos funcionales `RF.AE.05`, `RF.S.12` y `RF.S.13`. El asistente del evento confirma su asistencia a través de los diferentes métodos de confirmación.  

# 1. REQUSITOS
Hecho por Juan Córdoba y David Muñoz (13 de Diciembre)  

Los requisitos cumplidos son la confirmación de la asistencia del usuario mediante un código QR, conectarse a través de Bluetooth o confirmando un número. El sistema registra la confirmación de asistencia en su base de datos.  

Los escenarios por parte del asistente:  

![Es_ConfirmarAsist](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/5b8cd1a5-94b3-48b9-8133-51545100561c)  

![Es_ConfirmarAsist_Alt](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/29f849e4-8aec-491c-a567-2090df2f7f41)  

Por parte del servidor:  

![Es_generarQR](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/13d02352-63c6-49b5-bd93-fceb691a36b6)  

![Es_registrarAsist](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/baa71e86-7c00-41e1-b80d-14a836c4ef24)

# 2. ANÁLISIS
Hecho por Juan Córdoba y David Muñoz (13 de Diciembre)  

Hemos realizado un diagrama de clases de análisis para el asistente y otro para el servidor.  

![DAsist](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/17655e9e-3b17-451d-9a5a-4af4eff5afc8)  

![DServer](https://github.com/JorgeArroyo33/ISO2-2023-B04/assets/118215871/5a32fa23-8499-4f84-809d-6b7584927d9a)

>[!NOTE]  
> Hemos juntado los CDU23 y CDU24 en el diagrama porque el servidor genera métodos para que los asistentes puedan registrarse y también crea un evento para recoger las asistencias registradas.




