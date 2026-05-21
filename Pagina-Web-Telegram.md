1. Introducción

En este proyecto se realizo un sistema de monitoreo usando una ESP32. La idea principal fue poder medir temperatura, humedad y tambien detectar movimiento usando sensores conectados al microcontrolador.

Para medir las variables del ambiente se utilizo el sensor DHT11, y para la parte de movimiento se uso el sensor MPU6050. Con estos sensores el sistema puede saber como esta el ambiente y tambien si el dispositivo esta quieto, se movio o tuvo un movimiento mas fuerte.

El proyecto tambien cuenta con conexion WiFi, una pagina web para ver los datos y un bot de Telegram para recibir mensajes o consultar informacion. Ademas, se uso un buzzer para avisar con sonido cuando hay una alerta y un boton de panico para activar una alarma manual.

2. Objetivo del proyecto

El objetivo de este proyecto fue crear un sistema con ESP32 que pudiera leer temperatura, humedad y movimiento, y que mostrara esa informacion en una pagina web y por Telegram. Tambien se busco que el sistema pudiera avisar cuando alguna variable estuviera fuera de los limites normales.

3. Características principales

Medicion de temperatura.
Medicion de humedad.
Deteccion de movimiento.
Conexion a WiFi.
Pagina web local.
Uso de Telegram.
Alertas automaticas.
Buzzer para sonido.
Boton de panico.
Monitoreo desde el celular.

4. Hardware utilizado

ESP32

Es la placa principal del proyecto. Se encarga de recibir los datos de los sensores, procesarlos y manejar la conexion WiFi, la pagina web y las alertas.

Sensor DHT11

Este sensor fue usado para medir la temperatura y la humedad del ambiente.

Sensor MPU6050

Se utilizo para detectar movimiento mediante los datos del acelerometro. Con este sensor se puede saber si el sistema esta en reposo o si se movio.

Buzzer

El buzzer se uso para generar una alerta sonora cuando ocurre algun problema o cuando una variable esta fuera del rango establecido.

Pulsador

El pulsador se uso como boton de panico. Al presionarlo, el sistema puede generar una alerta manual.

Protoboard y jumpers

Se usaron para realizar las conexiones entre la ESP32 y los sensores.

5. Software utilizado

MicroPython
Thonny IDE
Libreria DHT
Libreria MPU6050
Librerias para WiFi
Telegram Bot API
Servidor web con sockets

6. Arquitectura del sistema

El sistema trabaja leyendo constantemente los sensores conectados a la ESP32. Primero se toman los datos del DHT11 para obtener temperatura y humedad. Despues se leen los datos del MPU6050 para revisar si hay movimiento.

Luego la ESP32 compara los valores con los limites configurados. Si todo esta normal, solo muestra los datos en la pagina web. Pero si algun valor sale del rango, el sistema cambia el estado de alarma, activa el buzzer y puede enviar un mensaje por Telegram.

7. Funcionamiento general

Inicio del sistema

Cuando se prende la ESP32, el programa empieza conectandose a la red WiFi. Luego se inicializan los sensores y el sistema queda listo para empezar a medir.

Lectura de sensores

El sensor DHT11 mide la temperatura y la humedad. El MPU6050 revisa el movimiento del dispositivo. Estos datos se van actualizando durante la ejecucion del programa.

Revision de alertas

El programa compara los valores medidos con los limites establecidos. Si la temperatura o la humedad estan muy altas o muy bajas, se activa una alerta. Tambien se genera alerta si se detecta movimiento o si se presiona el boton de panico.

Notificacion

Cuando ocurre una alerta, el sistema puede mostrarla en la pagina web, activar el buzzer y mandar un mensaje por Telegram.

8. Comunicación

La comunicacion principal del sistema se hace por WiFi. Gracias a esto la ESP32 puede crear una pagina web local y tambien comunicarse con Telegram.

En la pagina web se pueden ver los datos principales del sistema, como temperatura, humedad, movimiento y estado de alarma.

Por Telegram se pueden recibir alertas y tambien consultar algunos datos del sistema desde el celular.

9. Interfaz de usuario

El usuario puede revisar el sistema de dos formas. La primera es entrando a la pagina web con la IP de la ESP32. La segunda es usando Telegram, donde se pueden consultar los datos o recibir las alertas.

La pagina web es sencilla, pero muestra la informacion necesaria para saber si el sistema esta funcionando normal o si hay alguna alarma activa.

10. Sistema de alertas

El sistema tiene alertas para temperatura, humedad, movimiento y boton de panico.

Si la temperatura esta fuera del rango, se activa la alerta de temperatura. Si la humedad esta fuera del rango, se activa la alerta de humedad. Si las dos estan mal al mismo tiempo, se genera una alerta combinada.

Tambien se activa una alerta cuando el MPU6050 detecta movimiento o movimiento brusco. El boton de panico permite generar una alerta manual cuando sea necesario.

Las alertas pueden ser visuales en la pagina web, sonoras por medio del buzzer y remotas mediante Telegram.

11. Estructura del código

El codigo se organizo en varias partes. Una parte se encarga de la conexion WiFi, otra de leer el sensor DHT11, otra de leer el MPU6050, otra de revisar las alertas y otra de enviar mensajes por Telegram.

Tambien hay funciones para crear la pagina web, controlar el buzzer y revisar el boton de panico. Todo funciona dentro de un ciclo principal donde el sistema esta leyendo sensores y actualizando la informacion constantemente.

12. Resultados obtenidos

Al final se logro hacer un sistema que puede medir temperatura, humedad y movimiento usando la ESP32. Los datos se pueden ver en una pagina web y tambien se pueden recibir alertas por Telegram.

El buzzer funciono como alerta sonora y el boton de panico sirvio para activar una alarma manual. En general, el proyecto cumplio con la idea principal, que era monitorear el ambiente y avisar cuando algo estuviera fuera de lo normal.