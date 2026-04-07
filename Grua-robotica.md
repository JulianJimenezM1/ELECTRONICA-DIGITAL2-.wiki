Grúa Robótica con ESP32
Descripción general

El proyecto desarrolla una grúa robótica de escritorio con dos grados de libertad, controlada por un microcontrolador ESP32. El sistema permite al usuario interactuar directamente con la grúa mediante dispositivos analógicos, logrando movimientos suaves y proporcionales.

Adicionalmente, se incorporan funciones automáticas activadas por eventos externos, lo que permite ejecutar tareas sin intervención continua del usuario.

Objetivo

Implementar un sistema embebido capaz de:

Integrar señales analógicas como entradas de control
Manipular actuadores mediante señales PWM
Gestionar eventos en tiempo real usando interrupciones
Alternar entre modos de operación de manera eficiente
Arquitectura del sistema

El sistema está compuesto por tres bloques principales:

Entradas
Dispositivos analógicos para control de movimiento
Pulsadores para activación de eventos
Unidad de control
ESP32 como núcleo del sistema
Conversión de señales analógicas a digitales
Procesamiento y toma de decisiones según el estado
Salidas
Servomotores para generar movimiento
Indicadores visuales y sonoros para retroalimentación del usuario
Funcionamiento
Operación manual

El usuario controla directamente la posición de la grúa.
Las señales de entrada son procesadas en tiempo real, permitiendo movimientos continuos y precisos.

Operación automática

El sistema ejecuta acciones programadas cuando se detecta un evento externo.

Durante este modo:

Se ignoran temporalmente las entradas manuales
Se ejecuta una secuencia de movimientos definida
Se informa al usuario mediante indicadores

Al finalizar, el sistema retorna automáticamente al estado de control manual.

Implementación

El desarrollo se realizó empleando:

Conversión ADC para lectura de señales analógicas
Generación de PWM para el control de servomotores
Rutinas de interrupción para eventos externos
Técnicas de filtrado como antirrebote por software

La lógica del sistema se basa en una máquina de estados, permitiendo una transición clara entre modos de operación.

Resultados

Se logró un sistema:

Estable en su funcionamiento
Capaz de responder en tiempo real
Con transición fluida entre modos manual y automático

El comportamiento general demuestra una correcta integración entre hardware y software en un entorno embebido.