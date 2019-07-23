# Desarrollo de Agrotec
## Introducción del equipo
AgroTec está conformado por los estudiantes de ingeniería electrónica  Howen  Ruiz,  Mauricio  Castro,  David  Santos  y Sebastián Ramírez, los cuales con el fin de dar soluciones al campo  crean  un  sistema  que  apoya  y  mejora  la  producción de los cultivadores de cebolla cabezona. 

Howen Ruiz:
* Estudiante 9na. matrícula en ingeniería electrónica, Universidad Nacional de Colombia.
* Correo: hsruizm@unal.edu.co
* Número de contacto: +57 320 8516165

Mauricio Castro:
* Estudiante 8va. matrícula en ingeniería electrónica, Universidad Nacional de Colombia.
* Correo: maacastrogon@unal.edu.co
* Número de contacto: +57 322 9067795

David Santos:
* Estudiante 10ma. matrícula en ingeniería electrónica, Universidad Nacional de Colombia.
* Correo: daesantosbo@unal.edu.co
* Número de contacto: +57 311 2913629

Sebastían Ramírez:
* Estudiante 10ma. matrícula en ingeniería electrónica, Universidad Nacional de Colombia.
* Correo: jusramirezgu@unal.edu.co
* Número de contacto: +57 321 4557157

## ¿Por qué se creó AgroTec?

Para cosechar la cebolla cabezona es necesario realizar un proceso de secado. Usualmente este se realiza dejando la cebolla en el piso y a la sombra, lo cual puede tardar alrededor 15 días y generar pérdidas de hasta el 50% de la cosecha. Para acelerar esto se utilizan unos hornos de secado en los cuales se reduce la espera a 1 día.

En el departamento de Boyacá algunas asociaciones campesinas poseen estos hornos, pero tienen un problema importante; no se tiene cómo medir la humedad ni la temperatura dentro del bulbo, por lo que queda a consideración de quién está manejando el horno en qué momento retirar la cebolla.

Pasa solucionar esto el equipo de AgroTec desarrolla un dispositivo capaz de detectar estas variables, a la vez que se comunican por medio de una aplicación móvil o por envío de mensajes de texto.

## ¿Cómo es el funcionamiento?

Una vez se tienen las cebollas dentro del horno, en tres de ellas se introducen agujas (2 por bulbo) que van conectadas al sensor FC-28, el cual mide la conductividad interna y mediante una conversión se obtiene el dato de la humedad. Para tener la información de la temperatura se usa el sensor DHT11, que se encuentra dentro del horno directamente. La lectura de los datos se hacen con la FPGA de la tarjeta MATRIX Creator.




