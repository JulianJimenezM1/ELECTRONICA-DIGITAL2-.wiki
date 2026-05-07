# DODGER - Juego en ESP32 con OLED SSD1306

## Introducción

En este proyecto desarrollamos un videojuego llamado DODGER utilizando una ESP32 y una pantalla OLED SSD1306 programada en MicroPython.

La idea principal fue aplicar temas vistos en Electrónica Digital II como GPIO, comunicación I2C, PWM, debounce y máquinas de estado. El jugador controla un personaje que debe esquivar obstáculos que aparecen aleatoriamente mientras la dificultad aumenta poco a poco.

---

# Objetivos del Proyecto

## Objetivo General

Desarrollar un videojuego interactivo usando una ESP32, integrando botones, pantalla OLED, buzzer y control en tiempo real.

---

## Objetivos Específicos

- Implementar comunicación I2C con la pantalla OLED.
- Generar sonidos utilizando PWM y un buzzer.
- Implementar lectura de botones con debounce.
- Desarrollar una máquina de estados.
- Generar obstáculos aleatorios.
- Detectar colisiones entre el jugador y los obstáculos.
- Aplicar programación no bloqueante.

---

# Arquitectura del Sistema

Para el desarrollo del proyecto utilizamos:

- ESP32
- Pantalla OLED SSD1306
- Pulsadores
- Buzzer
- LED

Todos los componentes trabajan juntos para ejecutar el juego y mostrar la información en tiempo real.

---

# Descripción del Software

El programa fue desarrollado en MicroPython y organizado por secciones para facilitar el funcionamiento del juego.

El código incluye:

- configuración de hardware
- lectura de botones
- generación de obstáculos
- manejo de disparos
- detección de colisiones
- renderizado gráfico
- lógica principal del juego

Toda la lógica del sistema fue organizada mediante una máquina de estados.

---

# Máquina de Estados

Los estados implementados fueron:

- MENU → selección del modo de juego
- GAME → juego en ejecución
- PAUSE → pausa temporal
- GAME OVER → finalización de la partida

---

# Modos de Juego

## Clásico

En este modo el jugador debe esquivar obstáculos mientras la dificultad aumenta progresivamente.

---

## Tiempo

El jugador debe sobrevivir durante 60 segundos para ganar la partida.

---

## Hardcore

Este modo incluye:

- mayor velocidad
- más obstáculos
- sistema de disparos

---

# Resultados

Logramos desarrollar un videojuego funcional utilizando ESP32 y MicroPython.

Durante el proyecto integramos correctamente:

- entradas digitales
- comunicación I2C
- señales PWM
- temporización en tiempo real
- máquina de estados
- gráficos en pantalla OLED

Además, el juego funcionó de forma estable utilizando debounce y programación no bloqueante.