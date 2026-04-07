## Descripción general

Este proyecto consiste en el desarrollo de una grúa robótica de escritorio con dos grados de libertad, controlada mediante un microcontrolador ESP32. El sistema permite realizar movimientos controlados a partir de entradas analógicas, facilitando una interacción directa y precisa por parte del usuario.

Además, se integran funciones automáticas que se activan mediante pulsadores, permitiendo ejecutar rutinas sin necesidad de control continuo.

## Objetivo

Desarrollar un sistema embebido que permita:

- Utilizar señales analógicas para el control de movimiento  
- Controlar actuadores mediante modulación por ancho de pulso (PWM)  
- Implementar interrupciones para la gestión de eventos  
- Alternar entre modos de operación manual y automático  

## Arquitectura del sistema

El sistema se organiza en tres partes principales:

### Entradas
- Elementos analógicos para el control de posición  
- Pulsadores para la activación de funciones automáticas  

### Unidad de control
- Microcontrolador ESP32  
- Conversión de señales analógicas a digitales  
- Procesamiento de datos y control del sistema  

### Salidas
- Servomotores encargados del movimiento  
- Indicadores visuales y sonoros para el estado del sistema  

## Funcionamiento

### Operación manual

En este modo, el usuario controla directamente la grúa mediante las entradas analógicas.  
El sistema procesa continuamente estas señales, permitiendo un control suave y en tiempo real de los movimientos.

### Operación automática

Al activarse un evento mediante pulsadores, el sistema ejecuta una rutina predefinida.

Durante este proceso:

- Se suspende el control manual  
- Se realizan movimientos programados  
- Se activa señalización para indicar el estado del sistema  

Una vez finalizada la secuencia, el sistema retorna al modo manual.

## Implementación

Para el desarrollo del sistema se utilizaron:

- Lectura de señales mediante ADC  
- Generación de señales PWM para el control de servos  
- Interrupciones para detectar eventos externos  
- Antirrebote por software en los pulsadores  

El control general se basa en una máquina de estados que permite gestionar adecuadamente los diferentes modos de funcionamiento.

## Resultados

El sistema obtenido presenta:

- Funcionamiento estable  
- Respuesta adecuada en tiempo real  
- Cambio correcto entre modos de operación  

Se logra una integración eficiente entre los componentes de hardware y la lógica de control implementada.