En nuestro caso, el display de 7 segmentos que conseguimos fue uno de 4 dígitos, por lo que presentaba una configuración diferente al display de 7 segmentos de un bit.
Tuvimos que acoplar las conexiones a nuestros recursos con apoyo del datasheet tanto del display como del ESP32 (https://github.com/JacquiVA02/IoT/wiki/Conexiones-de-ESP32-con-Sensores-en-el-Protoboard#datasheet-esp32-38-pines-esp-wroom-32).


## Datasheet: Display 7 segmentos de 4 bits (cátodo común)

![ds7](https://user-images.githubusercontent.com/118231871/204128423-d6631fb1-f9fd-4900-93cd-9572e4e2113a.png)


## Conexiones implementadas
![image](https://user-images.githubusercontent.com/114626853/204298565-9461912a-703c-4308-9712-708ec35074d3.png)




## Implementación en Protoboard

![qqq](https://user-images.githubusercontent.com/118231871/204363896-42ff9d62-e986-4cd5-bc7f-3a02278fea15.jpg)


## Código en Arduino

El presente código lo que hace es imprimir dentro del display de 7 segmentos los números y letras del 0 a 15 consecutivamente en cierto periodo de tiempo. 

https://github.com/JacquiVA02/IoT/blob/main/seven_segment_display.ino

***

[Lectura y escritura en Firebase con Python](https://github.com/JacquiVA02/IoT/wiki/Leer-y-Escribir-en-Firebase-con-Python)
