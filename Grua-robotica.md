# Grúa Robótica con ESP32

## Descripción general
El proyecto desarrolla una grúa robótica de escritorio con dos grados de libertad, controlada por un microcontrolador ESP32. El sistema permite al usuario interactuar directamente con la grúa mediante dispositivos analógicos, logrando movimientos suaves y proporcionales.

Adicionalmente, se incorporan funciones automáticas activadas por eventos externos, lo que permite ejecutar tareas sin intervención continua del usuario.

---

## Objetivo
Implementar un sistema embebido capaz de:

- Integrar señales analógicas como entradas de control  
- Manipular actuadores mediante señales PWM  
- Gestionar eventos en tiempo real usando interrupciones  
- Alternar entre modos de operación de manera eficiente  

---

## Arquitectura del sistema

### Entradas
- Dispositivos analógicos para control de movimiento  
- Pulsadores para activación de eventos  

### Unidad de control
- Microcontrolador ESP32  
- Conversión de señales analógicas a digitales (ADC)  
- Procesamiento y lógica de control  

### Salidas
- Servomotores para generación de movimiento  
- Indicadores visuales y sonoros  

---

## Funcionamiento

### Modo manual
El usuario controla directamente la posición de la grúa mediante entradas analógicas.  
El sistema procesa estas señales en tiempo real, generando respuestas inmediatas en los actuadores.

### Modo automático
El sistema ejecuta rutinas programadas cuando se activa un evento mediante pulsadores.

Durante este modo:

- Se deshabilita temporalmente el control manual  
- Se ejecuta una secuencia de movimientos predefinida  
- Se activa señalización para informar el estado del sistema  

Al finalizar la rutina, el sistema retorna automáticamente al modo manual.

---

## Implementación

El sistema fue desarrollado utilizando:

- Conversión ADC para lectura de señales analógicas  
- Generación de señales PWM para el control de servomotores  
- Manejo de interrupciones para eventos externos  
- Implementación de antirrebote por software  

La lógica de control se basa en una máquina de estados que permite gestionar correctamente los diferentes modos de operación.

---

## Resultados

El sistema desarrollado presenta:

- Funcionamiento estable  
- Respuesta en tiempo real  
- Transiciones adecuadas entre modos de operación  

Se logra una integración efectiva entre hardware y software en un sistema embebido de control.

---

## Archivos del proyecto

```bash
main.py