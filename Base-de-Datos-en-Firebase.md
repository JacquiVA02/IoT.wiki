# Creación de Base de Datos en Firebase

Para crear la base de datos que utilizaremos durante todo el desarrollo del proyecto empleamos lo que es **Firebase**, la cual es  una plataforma digital diseñada para facilitar el desarrollo de aplicaciones web y móviles de calidad de una forma rápida y eficiente, además, es una plataforma online y gratuita perteneciente a Google.

> Accede a firebase desde el presente link:
      https://firebase.google.com/?hl=es-419&gclid=EAIaIQobChMI8Yek5q7L-wIVvhPUAR1gQgvqEAAYASAAEgKsFfD_BwE&gclsrc=aw.ds  

Al entrar a la plataforma no olvides iniciar sesión, firebase te permite ingresar utilizando una cuenta de Google:

![f1](https://user-images.githubusercontent.com/118231871/204103852-c8825efd-9f0b-400f-81ba-8b9d31a867ce.png)

Una vez que se ha accedido con un correo, podemos seleccionar _**“Comenzar”**_ para posteriormente dar clic en _**“Agregar proyecto”**_:

![f2](https://user-images.githubusercontent.com/118231871/204103870-0ae5a0d8-8bc3-4c4f-8a15-8fa1a392585d.png)
![f3](https://user-images.githubusercontent.com/118231871/204103932-86a23846-32b0-45a2-a166-58ae9def3135.png)

Una vez estemos comenzando a crear nuestro proyecto, debemos colocarle un nombre, dependerá de para qué lo estemos utilizando y daremos en _**"Continuar"**_:

![f4](https://user-images.githubusercontent.com/118231871/204104075-e85f32b7-9c04-43d9-979b-9efdcea956fd.png)

A continuación aparecerá ésta pestaña, como en nuestro proyecto no necesitaremos de Google Analytics, deshabilitaremos su uso, y una vez lo hayamos hecho, daremos clic en _**"Crear Proyecto"**_:

![f55](https://user-images.githubusercontent.com/118231871/204104579-d7e766e0-0d1f-4b14-843d-ba4c98d32342.PNG)


Esperaremos un poco y en cuestión de segundos nuestro proyecto estará listo para usarse dándole al botón de _**"Continuar"**_:

![f5 5](https://user-images.githubusercontent.com/118231871/204104709-ce952489-ddcf-482f-94cd-89200f4aae33.PNG)
![f6](https://user-images.githubusercontent.com/118231871/204104663-df4e72a0-a3bf-4f2b-b68e-a51658aa8052.png)

Una vez listo nuestro proyecto, tendremos acceso a la página de inicio de nuestra aplicación:

![f7](https://user-images.githubusercontent.com/118231871/204105211-da7dfca4-dcc0-4d75-879d-c3a96b774d64.png)

Dentro del apartado de _**"Compilación"**_ daremos clic en la pestaña que dice **_"Realtime Database"_**, la cual nos permitirá crear una base de datos en tiempo real:

![f12](https://user-images.githubusercontent.com/118231871/204105856-c5184990-3ec4-46d6-a62f-0c83eeb20b23.PNG)

Una vez dentro del apartado crearemos una base de datos:

![f13](https://user-images.githubusercontent.com/118231871/204106001-5bfd5272-f020-482b-aee4-3be8e70f3abc.PNG)


Para las configuraciones dejaremos la ubicación tal cual cómo está, y para las reglas de seguridad seleccionaremos comenzar en **modo prueba**:

![f14](https://user-images.githubusercontent.com/118231871/204106140-9e2657bf-1c94-4e04-9213-ae70882d5423.PNG)
![f15](https://user-images.githubusercontent.com/118231871/204106141-3ea4f381-d1a0-48d8-acf6-7286b312e6a3.PNG)

Listo, ya tenemos creada nuestra base de datos:

![f16](https://user-images.githubusercontent.com/118231871/204106256-6c8b7bfc-aba3-4fa1-87c5-36f121826fda.PNG)




# Dar Permisos Anónimos a la Base de Datos

Para lograr que nuestra placa ESP32 sea capaz de enviar libremente datos a nuestra base de datos, es necesario hacer algunas modificaciones, las cuales presentaremos paso a paso a continuación.

Una vez creada nuestra base de datos, vamos a ingresar al apartado de _**"Reglas"**_:

![f17](https://user-images.githubusercontent.com/118231871/204106442-7cb0e33c-ee55-45a7-bd03-52414d535445.PNG)

A continuación haremos los siguientes cambios y daremos en _**"Publicar"**_:

![f18](https://user-images.githubusercontent.com/118231871/204106503-fb0723ae-3a9c-4a64-90f3-fa2cf095d720.PNG)


Ahora, dentro del apartado de _**"Compilación"**_ daremos clic en la pestaña que dice **_"Authentication"_**:

![f8](https://user-images.githubusercontent.com/118231871/204105439-7dcb1edb-44f0-4f8a-982e-1afc74197d39.PNG)

Una vez dentro, daremos clic en _**"Comenzar"**_:

![f9](https://user-images.githubusercontent.com/118231871/204105507-40ec3b63-bf1c-4519-9a09-69bb51bd1aee.PNG)

Daremos clic en el apartado que dice _**"Anónimo"**_, cuando se nos abra la pestaña habilitaremos dicha opción y guardaremos:

![f10](https://user-images.githubusercontent.com/118231871/204105694-0b8a4702-6606-4095-9899-9854ee14a17b.PNG)
![f11](https://user-images.githubusercontent.com/118231871/204105695-c559e380-3913-4232-9f27-b1f432603a49.PNG)


# Dar Acceso con correo electrónico y contraseña a la Base de Datos

Además del permiso anónimo para acceder a nuestra base de datos, también configuraremos los accesos para que los usuarios puedan registrarse por medio de un correo electrónico y una contraseña siguiendo los pasos de las siguientes imágenes:

![c1](https://user-images.githubusercontent.com/118231871/204146212-e94cb0cf-71fa-4c10-a464-18942882ef63.PNG)

![c2](https://user-images.githubusercontent.com/118231871/204146217-15390fa5-b2cf-4cd1-ac83-a052ab40a0a3.PNG)



# URL de mi Base de datos

La URL de la base de datos se encuentra dentro de Realtime Database:

![f19](https://user-images.githubusercontent.com/118231871/204123552-9c156e30-c893-40ea-9d83-f22718c78e95.PNG)



# Creación de App en Firebase

Para la creación de nuestra aplicación, ingresaremos a **Configuración de proyecto**, donde bajaremos hasta llegar a la última opción.

![p1](https://user-images.githubusercontent.com/118231871/204160323-bbc991c3-cb1b-45b6-8b73-80ef3c390d99.PNG)

Al llegar al apartado de **"Tus apps"**, creamos una nueva al hacer clic en el botón azul con el símbolo **</>**:

![p2](https://user-images.githubusercontent.com/118231871/204160376-f0b6e6d0-a21b-4468-80d0-50dcaf4d4848.PNG)

Una vez dentro, agregaremos un nombre a nuestra nueva app y la registraremos.

![p3](https://user-images.githubusercontent.com/118231871/204160454-983ac825-32a2-43e1-8f6a-31875b2c6bc5.PNG)

Seleccionaremos la opción de **"Usar npm"** y posteriormente daremos clic en el botón **"Ir a consola"**:

![p4](https://user-images.githubusercontent.com/118231871/204160475-8a025303-e47c-44b6-a3f4-701596d47123.PNG)

![p5](https://user-images.githubusercontent.com/118231871/204160532-42ea9516-dd61-4b9d-b29f-fb94388f0612.PNG)

¡Y listo!, ya tenemos nuestra aplicación.



# Claves de acceso a la App (ApiKey)

Para poder tener acceso a nuestra aplicación y a la base de datos, debemos obtener las claves de acceso necesarias.

Éstas las podemos encontrar en el apartado **"Tus apps"** dentro de la Configuración de proyecto.

![p6](https://user-images.githubusercontent.com/118231871/204160654-5956c5e9-33b5-4e68-8b72-d9b787927b04.PNG)

Bajamos un poco y encontraremos las claves dentro de la configuración del SDK, son las que se encuentran dentro del rectángulo rojo:

![p7](https://user-images.githubusercontent.com/118231871/204160787-784aa266-d611-4295-8c38-64fb17af2f34.PNG)

***

[Creación de Aplicación móvil en AppInventor](https://github.com/JacquiVA02/IoT/wiki/Creaci%C3%B3n-de-Aplicaci%C3%B3n-M%C3%B3vil-con-AppInventor)
