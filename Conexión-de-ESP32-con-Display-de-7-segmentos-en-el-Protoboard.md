En nuestro caso, el display de 7 segmentos que conseguimos fue uno de 4 dígitos, por lo que presentaba una configuración diferente al display de 7 segmentos de un bit.
Tuvimos que acoplar las conexiones a nuestros recursos con apoyo del datasheet tanto del display como del ESP32 (https://github.com/JacquiVA02/IoT/wiki/Conexiones-de-ESP32-con-Sensores-en-el-Protoboard#datasheet-esp32-38-pines-esp-wroom-32).


## Datasheet: Display 7 segmentos de 4 bits (cátodo común)

![ds7](https://user-images.githubusercontent.com/118231871/204128423-d6631fb1-f9fd-4900-93cd-9572e4e2113a.png)


## Conexiones implementadas
![image](https://user-images.githubusercontent.com/114626853/204245796-9ff3ffe5-c0ea-4dc0-ad7f-9ccf8440c62c.png)



## Implementación en Protoboard


## Código en Arduino

El presente código lo que hace es imprimir dentro del display de 7 segmentos los números y letras del 0 a 15 consecutivamente en cierto periodo de tiempo. 

https://github.com/JacquiVA02/IoT/blob/main/seven_segment_display.ino

