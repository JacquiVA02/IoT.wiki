# Materiales: Hardware
* Cable USB micro USB

![image](https://user-images.githubusercontent.com/114626853/204360556-01648d4a-76f4-481b-aa5a-19729cd334b8.png)

* Placa ESP32

Asegúrate de que el modelo de tu placa sea VROOM, por ejemplo: ESP VROOM 32.

![ESP32](https://user-images.githubusercontent.com/118231871/204291779-2afb4e9b-6484-4a6b-926d-c5dee68a12b0.jpg)

* Protoboard

![image](https://user-images.githubusercontent.com/114626853/204342997-80c73c3f-ecd6-4ddf-9bce-22f7d8db5a63.png)

* Jumpers (macho-macho y macho-hembra)

![image](https://user-images.githubusercontent.com/114626853/204360667-c52adfac-2ccf-4cc3-8ba2-5e62e33abfea.png)

* Resistencias de 1.99 KOHM

![image](https://user-images.githubusercontent.com/114626853/204342582-e9d65f8b-eff4-420f-a547-b524706bf218.png)

* Display de 7 segmentos

El que utilizamos fue un display de 4 bits, sin embargo, también puede utilizarse el display de 1 bit el cual es más barato y mayormente implementado.

![image](https://user-images.githubusercontent.com/114626853/204342369-a5f6c304-86e4-49b5-8c9b-9ec672c8236c.png)


### Sensores
Los sensores implementados en dicho proyecto son opcionales y dependen de los requerimientos necesarios.
Para la realización de dicha solución, implementamos los siguientes:
* DHT11: Sensor de temperatura y humedad

![STemp](https://user-images.githubusercontent.com/118231871/204291189-7037ca2a-4945-48c9-ab02-a7bdd51f5a78.jpg)

* MQ-135: Sensor de Calidad de Aire

![SGas](https://user-images.githubusercontent.com/118231871/204291423-316b4b99-11bf-4820-9302-ab375bb49d57.jpg)

* HR-SR04: Sensor de distancia (ultrasónico)

![SDistancia](https://user-images.githubusercontent.com/118231871/204291450-ad4dce9a-36b4-4b0a-ae5c-53caa9361001.jpg)

* MPU6050: Sensor de Aceleración y Rotación

![sAceleracion](https://user-images.githubusercontent.com/118231871/204379407-468d3df7-105e-4962-a944-4585b8b4d3d8.jpg)

# Materiales: Software
Los programas que utilizamos para el desarrollo de nuestro proyecto en el ámbito de Software fueron:
* ## Arduino
El entorno de desarrollo integrado de Arduino es una aplicación multiplataforma que está escrita en el lenguaje de programación Java. 
La implementación de éste IDE dentro del proyecto reside en el uso del ESP32 y los demás componentes electrónicos que requieren de códigos en lenguaje C para conectarse unos con otros.

 [Link de descarga de Arduino IDE](https://www.arduino.cc/en/software/OldSoftwareReleases)


**NOTA:** Versiones recomendadas para el correcto funcionamiento: 1.8.16 y 1.8.13.

No te recomendamos descargar las versiones más actuales debido a algunos problemas que presentamos durante el desarrollo del proyecto.

Una vez descargado el software, para agregar el ESP32 debemos incluir alguna de las siguientes URL en el apartado **Gestor de URLs Adicionales de Tarjetas**:

* https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

* https://dl.espressif.com/dl/package_esp32_index.json


Para esto pulsaremos **Archivo** --> **Preferencias**

![image](https://user-images.githubusercontent.com/114626853/204336454-13dbf029-cd0a-42e7-ac91-4150d817de4c.png)

![image](https://user-images.githubusercontent.com/114626853/204337056-44189aea-1250-4a8f-8b52-acf1c5db6957.png)

Además se requiere instalar la paquetería de la _Placa ESP32_, siguiendo estos pasos:
**Herramientas** --> **Placa...** --> **Gestor de tarjetas**

![image](https://user-images.githubusercontent.com/114626853/204341601-bcdea097-f74b-4963-9859-3e0157dee5ad.png)
![image](https://user-images.githubusercontent.com/114626853/204341956-c4012943-4cf7-4789-9bea-0b489bab6245.png)


* ## Uso del Lenguaje Python: Thonny 
El requisito de éste proyecto requería del uso del lenguaje de programación "Python", por lo que realmente el uso de un IDE queda libre y abierto a las preferencias personales, siempre y cuando se pueda hacer uso del lenguaje y las librerías necesarias para el funcionamiento del código.

Sin embargo, si no conoces algún IDE que puedas utilizar, te recomendamos **Thonny**, el cual es un entorno de desarrollo integrado para Python diseñado para principiantes, además, fue el entorno de desarrollo que utilizamos para la realización del proyecto.

[Link de descarga de Thonny](https://thonny.org/)

***

[Creación de una base de datos en Firebase](https://github.com/JacquiVA02/IoT/wiki/Base-de-Datos-en-Firebase)