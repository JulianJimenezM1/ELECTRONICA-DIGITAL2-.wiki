# 🧠 Sistema de Medición de Reflejos con ESP32

## 📌 Descripción

El presente proyecto consiste en el diseño e implementación de un sistema digital capaz de medir el tiempo de reacción de uno o dos jugadores ante estímulos visuales (LEDs) y sonoros (buzzer).

El sistema está basado en un microcontrolador ESP32, el cual genera señales aleatorias, detecta la respuesta de los usuarios mediante pulsadores y calcula con precisión el tiempo de reacción. Además, incorpora un sistema de puntuación y múltiples modos de juego.

---

## ⚙️ Características del Sistema

- Generación de estímulos aleatorios (LEDs y buzzer)
- Medición precisa del tiempo de reacción
- Soporte para 1 o 2 jugadores
- Sistema de puntuación con penalización por errores
- Implementación de interrupciones externas
- Control antirrebote (debouncing) por software
- Manejo directo de registros del microcontrolador
- Visualización de resultados en terminal
- Botón de inicio y finalización del juego

---

## 🎯 Objetivos

### Objetivo General
Desarrollar un sistema digital interactivo que permita medir y analizar el tiempo de reacción de los usuarios.

### Objetivos Específicos

- Aplicar conceptos de Electrónica Digital II en un sistema funcional
- Implementar interrupciones externas para mejorar la respuesta del sistema
- Diseñar un sistema de medición basado en eventos digitales
- Optimizar la precisión mediante manipulación directa de registros
- Implementar técnicas de antirrebote en entradas digitales

---

## 🕹️ Modos de Juego

### 🔹 Modo Normal
- Se activa un estímulo aleatorio (LED o buzzer)
- El jugador debe presionar el botón correcto lo más rápido posible
- Se mide el tiempo de reacción
- Se asigna puntaje
- Penalización por errores

---

### 🔹 Modo Multijugador
- Dos jugadores compiten simultáneamente
- Gana quien reaccione primero
- Se lleva un conteo acumulativo de puntajes

---

### 🔹 Modo "Simón Dice"
- Secuencia de estímulos que el jugador debe memorizar
- Uso de 3 LEDs y buzzer
- Incremento progresivo de dificultad
- Finaliza al cometer un error
- Retorna automáticamente al modo normal

---

## 🔧 Especificaciones Técnicas

- **Microcontrolador:** ESP32
- **Entradas:** Pulsadores (con antirrebote por software)
- **Salidas:**
  - 3 LEDs
  - 1 buzzer (PWM)
- **Tiempo aleatorio:** 1 a 10 segundos
- **Interrupciones:**
  - Cambio de modo de juego
  - Finalización del sistema
- **Programación:** Manipulación directa de registros

---

## 📊 Funcionamiento General

1. El usuario selecciona el modo de juego
2. Se genera un estímulo aleatorio
3. El sistema inicia la medición de tiempo
4. El jugador responde mediante pulsador
5. Se calcula el tiempo de reacción
6. Se actualiza la puntuación
7. Se repite el ciclo hasta finalizar el juego

---

## 🏁 Resultados Esperados

- Medición precisa del tiempo de reacción
- Respuesta rápida gracias al uso de interrupciones
- Interfaz simple e intuitiva
- Sistema robusto frente a rebotes en botones
