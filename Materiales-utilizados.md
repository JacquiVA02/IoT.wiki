# Materiales: Hardware
* Cable USB micro USB
* Placa ESP32

Asegúrate de que el modelo de tu placa sea VROOM, por ejemplo: ESP VROOM 32.

![ESP32](https://user-images.githubusercontent.com/118231871/204126536-0e447060-bafe-4c96-acbc-e723ce7eb2a8.jpg)

* Protoboard
* Jumpers (macho-macho y macho-hembra)
* Resistencias
* Display de 7 segmentos

El que utilizamos fue un display de 4 bits, sin embargo, también puede utilizarse el display de 1 bit el cual es más barato y mayormente implementado.




### Sensores
Los sensores implementados en dicho proyecto son opcionales y dependen de los requerimientos necesarios.
Para la realización de dicha solución, implementamos los siguientes:
* DHT11: Sensor de temperatura y humedad

![STemp](https://user-images.githubusercontent.com/118231871/204126559-011ab5d1-620e-41b4-b64f-51d680154ec6.jpg)

* MQ-135: Sensor de gas

![SGas](https://user-images.githubusercontent.com/118231871/204126562-f27553a0-7272-4d1b-836f-1c2812b50224.jpg)

* HR-SR04: Sensor de distancia (ultrasónico)

![SDistancia](https://user-images.githubusercontent.com/118231871/204126568-31e3e5ac-ea17-4d59-9e90-c259d9b23c54.jpg)

* MPU6050: Sensor de Aceleración y Rotación


# Materiales: Software
Los programas que utilizamos para el desarrollo de nuestro proyecto en el ámbito de Software fueron:
* ## Arduino
El entorno de desarrollo integrado de Arduino es una aplicación multiplataforma que está escrita en el lenguaje de programación Java. 
La implementación de éste IDE dentro del proyecto reside en el uso del ESP32 y los demás componentes electrónicos que requieren de códigos en lenguaje C para conectarse unos con otros.

> Link de descarga de Arduino IDE -> https://www.arduino.cc/en/software/OldSoftwareReleases

**NOTA:** Versiones recomendadas para el correcto funcionamiento: 1.8.16 y 1.8.13.

No te recomendamos descargar las versiones más actuales debido a algunos problemas que presentamos durante el desarrollo del proyecto.


* ## Uso del Lenguaje Python: Thonny 
El requisito de éste proyecto requería del uso del lenguaje de programación "Python", por lo que realmente el uso de un IDE queda libre y abierto a las preferencias personales, siempre y cuando se pueda hacer uso del lenguaje y las librerías necesarias para el funcionamiento del código.

Sin embargo, si no conoces algún IDE que puedas utilizar, te recomendamos **Thonny**, el cual es un entorno de desarrollo integrado para Python diseñado para principiantes, además, fue el entorno de desarrollo que utilizamos para la realización del proyecto.
> Link de descarga de Thonny -> https://thonny.org/