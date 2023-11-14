# Uso de las herramientas del proyecto  

Con el objetivo de facilitar el intercambio de información acerca de las distintas tecnologías utilizadas en este proyecto, hemos decidido crear una apartado en la `Wiki` en el que se explicarán todos los conocimientos que vayamos aprendiendo.

Con este apartado, buscamos plasmar el conocimiento de forma escrita para que el resto de integrantes del grupo tengan disponibilidad en el acceso a esta información y, además, para refrescar los conceptos rápidamente en el caso de olvidarlos o tener dudas posteriormente.

## Uso de GitHub con Eclipse

Para usar el entorno de desarrollo Eclipse con GitHub y poder subir nuestro trabajo a este repositorio. Vamos a seguir los siguientes pasos:

1. Descargarnos la aplicación de escritorio de GitHub
2. Clonamos nuestro repositorio en la nube en local usando esta aplicación
3. Asignamos a nuestro proyecto Eclipse un repositorio local desde la vista Package Explorer en nuestro proyecto team > share project > y ponemos la ruta local del repositorio
4. Abrimos en window > show view > other > git > git Staging y git repositories
5. Nos situamos en **la rama correspondiente** donde queremos hacer push de los cambios que se muestran en la vista git staging
6. Pasamos los archivos de Unstaged Changes a Staged Changes en la vista git staging 
7. Pulsamos push HEAD y nos pedira un usuario de git y una contraseña de tipo token que se crea en el apartado: https://github.com/settings/tokens
8. Pegamos nuestra contraseña y podremos subir los cambios al repositorio 

## Uso de Maven con Eclipse
**Los pasos 1, 3 y 4 son opcionales si ya se tienen configurados**
1. Descargamos e instalamos la aplicación de escritorio de GitHub
2. Descargamos Maven desde el siguiente enlace: https://maven.apache.org/
3. Descargamos e instalamos el JDK 17 si no lo tenemos. https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html
4. Añadimos el JDK a las variables del entorno del sistema, para ello vamos al buscador de Windows y buscamos Editar variables de entorno > Variables de entorno > Nueva (En el panel de "Variables del sistema"). Una vez aqui, colocamos como nombre "JAVA_HOME", y como valor vamos a añadir la ruta donde se nos instaló el JDK,  en mi caso "C:\Program Files\Java\jdk-17"
5. Añadir al PATH la variable de entorno de "JAVA_HOME". Para ello nos vamos a la variable llamada "Path" y le damos doble click > Nuevo. Una vez estamos en ese menú ponemos "%JAVA_HOME%\bin"
6.  Añadimos Maven a las variables del entorno del sistema, para ello vamos al buscador de Windows y buscamos Editar variables de entorno > Variables de entorno > Nueva (En el panel de "Variables del sistema"). Una vez aqui, colocamos como nombre "M2_HOME", y como valor vamos a añadir la ruta donde se encuentra la carpeta de Maven que hemos descargado anteriormente, en mi caso "C:\Program Files\Java\apache-maven-3.9.5"
7. Añadir al PATH la variable de entorno de "M2_HOME". Para ello nos vamos a la variable llamada "Path" y le damos doble click > Nuevo. Una vez estamos en ese menú ponemos "%M2_HOME%\bin"
8. Comprobar que hemos hecho los pasos correctamente, para ellos abrimos una consola de comandos (cmd) y escribimos el comando de "java -version" para el JDK y "mvn -v" para Maven
9. Instalar plugins para Eclipse. Para esto nos vamos al apartado  de Help > Install new Software. En el apartado de Work with ponemos "Juno - http://download.eclipse.org/releases/juno" y en el buscador de abajo ponemos "m2", después seleccionamos todos y los instalamos.