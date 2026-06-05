# Cuna Multifuncional Inteligente

## Introducción

La Cuna Multifuncional Inteligente es un sistema desarrollado con ESP32, sensores y actuadores. Su función principal es monitorear el ambiente donde se encuentra el bebé y activar alertas o respuestas automáticas cuando sea necesario.

El sistema permite medir temperatura, humedad, iluminación, presencia y movimiento de la cuna.

---

## Objetivo General

Diseñar una cuna inteligente capaz de monitorear condiciones ambientales y detectar movimiento usando un ESP32.

## Objetivos Específicos

* Medir temperatura y humedad con el sensor DHT11.
* Detectar iluminación mediante un sensor de luz.
* Detectar movimiento con el MPU6050.
* Activar alarmas visuales y sonoras.
* Controlar ventilador, módulo Peltier y servo motor.

---

## Componentes del Sistema

### Entradas

* Sensor DHT11
* Sensor de luz
* Sensor MPU6050
* Botón de presencia

### Procesamiento

* ESP32
* Lectura de sensores
* Comparación de valores
* Activación de alarmas
* Control de actuadores

### Salidas

* Ventilador
* Módulo Peltier
* Servo motor
* LED verde
* LED rojo
* Buzzer

---

## Funcionamiento

El sistema verifica si hay presencia del bebé en la cuna. Si no hay presencia, los actuadores permanecen apagados. Si se detecta presencia, se inicia el monitoreo de sensores.

Cuando la temperatura supera el límite establecido, se activa el ventilador, el módulo Peltier y una alarma. Si la humedad está fuera del rango permitido, también se genera una alerta.

El sensor de luz permite identificar si el ambiente está iluminado u oscuro. El sensor MPU6050 detecta movimientos de la cuna y, si el movimiento es brusco, se activa el buzzer, el LED rojo y el servo motor.

---

## Sistema de Alarmas

Las alarmas se activan por:

* Temperatura alta.
* Humedad fuera de rango.
* Movimiento brusco.
* Varias condiciones al mismo tiempo.

Cuando hay alarma:

* Se enciende el LED rojo.
* Suena el buzzer.
* Se ejecuta la acción correspondiente.

---

## Resultados

Se logró desarrollar una cuna inteligente funcional con ESP32. El sistema permite monitorear variables ambientales, detectar movimiento y activar actuadores para mejorar la seguridad y comodidad del bebé.

---

## Conclusión

El proyecto demuestra el uso de sensores, actuadores y sistemas embebidos para crear una solución tecnológica orientada al cuidado infantil.
