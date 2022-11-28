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

![ar2 2](https://user-images.githubusercontent.com/118231871/204347308-565a849f-9d2d-4e86-a805-8bd4755e17d5.PNG)

La última configuración que debe realizarse es en la siguiente sección de código.
En el primer apartado se debe ingresar el APIKEY de la base de datos.
En el segundo apartado se debe colocar la URL de dicha base.

![ar3](https://user-images.githubusercontent.com/118231871/204347930-c63d2ba4-94cd-4b57-9ced-d591db3d3156.PNG)


**CÓDIGO FINAL DEL RETO ->** https://github.com/JacquiVA02/IoT/blob/main/esp32_firebase_reto.ino


# Resultados/Salidas obtenidas
## Cuando numero es menor a 9

Pantalla en AppInventor:

![prue1](https://user-images.githubusercontent.com/118231871/204352322-e738a37b-7f8c-401e-ad49-f0467e6903be.jpg)

Salida de Python en Thonny:

![prue1 1](https://user-images.githubusercontent.com/118231871/204353208-813f70c3-266d-4f38-9aad-6370e578f18a.jpg)

Información en Base de Datos:

![prueU](https://user-images.githubusercontent.com/118231871/204354623-b7649235-f9c9-4238-83f9-4c90113d4ca6.PNG)

Display de 7 segmentos:

![prue111](https://user-images.githubusercontent.com/118231871/204354215-5cad46b7-5756-40b7-b418-a9e6d284ace2.jpg)




## Cuando numero es mayor a 9

Pantalla en AppInventor:

![prue2](https://user-images.githubusercontent.com/118231871/204353463-f92448d8-c009-43ba-8dcb-7943db55aabc.jpg)

Salida de Python en Thonny:

![prue2 2](https://user-images.githubusercontent.com/118231871/204353758-428fcd2e-4477-4285-9b9c-be514d0a5527.jpg)

Información en Base de Datos:

![prueD](https://user-images.githubusercontent.com/118231871/204354729-afa1c6d8-5c73-4f1e-9c3d-a321dbb971c7.PNG)

Display de 7 segmentos:

![prue222](https://user-images.githubusercontent.com/118231871/204354236-df657c39-c5e6-4ec7-9d10-cbb408d058a4.jpg)

***

[Conclusiones](https://github.com/JacquiVA02/IoT/wiki/Conclusi%C3%B3n)