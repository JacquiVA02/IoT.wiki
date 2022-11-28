# Conexiones Finales

Las siguientes imágenes demuestran nuestro resultado final de la implementación de los sensores con la placa ESP32 en el protoboard.

![proto1](https://user-images.githubusercontent.com/118231871/204335860-5e4421a2-b521-4084-b04d-2f6253ac49ee.jpg)

![proto2](https://user-images.githubusercontent.com/118231871/204335877-3b494ca7-37bb-4538-b135-b23ec27da4de.jpg)

![proto3](https://user-images.githubusercontent.com/118231871/204335923-fda343f0-53aa-4b0b-b8ed-9175ae20f0ca.jpg)



# Aplicación Final en AppInventor
## Interfaz

![fin1](https://user-images.githubusercontent.com/118231871/204315911-db0b0b7b-0b43-4573-b38f-d09ba158aa69.PNG)

## Bloques

![fin2](https://user-images.githubusercontent.com/118231871/204317169-58ab8ccb-d31c-4a76-9774-6b25853ce6d9.PNG)
![fin3](https://user-images.githubusercontent.com/118231871/204317185-f0dc3067-1943-41fd-9258-26eb69ced4d9.PNG)

> Descarga del proyecto completo en AppInventor (.aia) -> https://github.com/JacquiVA02/IoT/blob/main/FirebaseDemo.aia



# Código Final en Arduino

En el presente código final se implementaron partes de los códigos de arduino utilizados para comprobar el funcionamiento de los sensores dentro del apartado: https://github.com/JacquiVA02/IoT/wiki/Conexiones-de-ESP32-con-Sensores-en-el-Protoboard, con el fin de seguir obteniendo los datos físicos que envía cada uno de ellos.

Además, se añadieron nuevas librerías y partes de código que permiten el enlace con la base de datos en firebase y además la conexión al internet de la institución, es decir, del Tecnológico de Monterrey a través del correo institucional y la contraseña de dicho correo; dichas partes de código las explicaremos a continuación.

Al inicio del código se importan las librerías que son necesarias para la ejecución.

![arbueno](https://user-images.githubusercontent.com/118231871/204341214-e7ce0233-3a88-49ad-b99c-276d4c360ffa.PNG)

Para poder conectar el proyecto al internet de la institución y al proyecto en firebase, debemos colocar tanto nuestro correo electrónico como la contraseña de éste en el apartado siguiente:

![ar2](https://user-images.githubusercontent.com/118231871/204347091-9101b5ac-9e8e-496e-913d-719126030d61.PNG)

**CÓDIGO FINAL DEL RETO ->** https://github.com/JacquiVA02/IoT/blob/main/esp32_firebase_reto.ino


# Resultados/Salidas obtenidas

