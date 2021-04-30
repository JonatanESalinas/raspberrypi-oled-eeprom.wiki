Bienvenido a la wiki del repositorio raspberrypi-oled-eeprom.

En esta Wiki, se describe el código fuente utilizado para cumplir con cada punto del examen práctico del segundo parcial, de la materia de Arquitectura de Computadoras.

Equipo: Carlos Mario Bielma, Alonso Saldaña Millán, Jonatan Salinas.

En resumen, este examen práctico consiste en almacenar una serie de datos en una memoria EEPROM modelo 24LC256, y después leerlos para realizar operaciones con ellos. Así también, se hace uso de una pantalla OLED de 128x64 para mostrar los datos de las operaciones hechas. Tanto la memoria EEPROM como la pantalla OLED hacen uso del protocolo I2C, y se conectan al puerto 1 de I2C de una Raspberry Pi 4, donde ésta hace la función de maestro.

El video demostrativo de este examen práctico es el siguiente: https://youtu.be/j69XwDKbGkw
