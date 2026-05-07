# DODGER - Juego en ESP32 con OLED SSD1306

## Introducción

DODGER es un videojuego desarrollado en MicroPython utilizando un ESP32 y una pantalla OLED SSD1306. El proyecto fue realizado con el objetivo de aplicar conceptos de electrónica digital y programación embebida, integrando periféricos, control en tiempo real y manejo de eventos.

El jugador controla un personaje que debe esquivar obstáculos generados aleatoriamente mientras la dificultad aumenta progresivamente.

---

# Objetivos del Proyecto

## Objetivo General

Desarrollar un videojuego interactivo utilizando un ESP32, integrando control de entradas, comunicación I2C, señales PWM y lógica de estados.

---

## Objetivos Específicos

- Implementar comunicación I2C con una pantalla OLED.
- Utilizar PWM para generar sonidos con un buzzer.
- Implementar lectura de botones con debounce.
- Desarrollar una máquina de estados.
- Generar obstáculos dinámicos.
- Implementar detección de colisiones.
- Aplicar programación no bloqueante.

---

# Arquitectura del Sistema

El sistema está compuesto por:

- ESP32
- Pantalla OLED SSD1306
- Pulsadores
- Buzzer
- LED

La interacción entre estos elementos permite ejecutar el videojuego y mostrar información en tiempo real.

---

# Descripción del Software

El software fue desarrollado en MicroPython utilizando programación modular.

El programa se divide en:

- configuración de hardware
- manejo de botones
- generación de obstáculos
- control de disparos
- detección de colisiones
- renderizado gráfico
- lógica principal del juego

La estructura general se organizó utilizando una máquina de estados.

---

# Máquina de Estados

- MENU → selección de modo
- GAME → ejecución del juego
- PAUSE → pausa temporal
- GAME OVER → finalización de partida

---

# Modos de Juego

## Clásico

La dificultad aumenta progresivamente mientras el jugador evita obstáculos.

---

## Tiempo

El jugador debe sobrevivir durante 60 segundos.

---

## Hardcore

Incluye:

- mayor velocidad
- más obstáculos
- sistema de disparos

---

# Resultados

Se logró desarrollar un videojuego funcional utilizando ESP32 y MicroPython.

El sistema integró correctamente:

- entradas digitales
- comunicación I2C
- señales PWM
- temporización en tiempo real
- control mediante máquina de estados
- renderizado gráfico en OLED