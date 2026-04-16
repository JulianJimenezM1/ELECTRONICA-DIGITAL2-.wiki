# SEGUIMIENTO 3 - Sistema avanzado de adquisición de señal ECG

## 📄 Descripción general

Este proyecto consiste en la implementación de un sistema de adquisición de señal biomédica utilizando un microcontrolador ESP32.

El sistema permite capturar una señal analógica proveniente de un sensor ECG, convertirla a formato digital mediante el ADC interno y aplicar diferentes técnicas de filtrado digital con el fin de mejorar la calidad de la señal.

---

## 🎯 Objetivo

Desarrollar un sistema capaz de adquirir, procesar y visualizar una señal biomédica en tiempo real, integrando conceptos como:

- Conversión analógica-digital (ADC)  
- Frecuencia de muestreo  
- Procesamiento digital de señales  

---

## ⚙️ Metodología

### 📥 Adquisición de señal

Se utiliza el ADC del ESP32 configurado a 12 bits, lo que permite obtener valores digitales en un rango de 0 a 4095 a partir de la señal analógica del sensor ECG.

---

### ⏱️ Frecuencia de muestreo

Se implementa una frecuencia de muestreo de **200 Hz**, controlada mediante un Timer hardware, garantizando una adquisición periódica de la señal y cumpliendo con el criterio de Nyquist para señales biomédicas.

---

### 🧠 Filtrado digital

Se implementan tres tipos de filtros digitales:

- **Filtro de promedio móvil:** suaviza la señal reduciendo el ruido de alta frecuencia.  
- **Filtro de mediana:** elimina valores atípicos o picos espurios.  
- **Filtro exponencial (IIR):** realiza un suavizado progresivo combinando valores actuales y anteriores.  

Los filtros pueden ser activados de manera individual o en cascada, permitiendo analizar su efecto sobre la señal.

---

### 🔄 Procesamiento

Los datos adquiridos son procesados en tiempo real. La señal puede ser filtrada según la configuración seleccionada por el usuario, permitiendo comparar la señal original con la señal procesada.

---

## 📊 Resultados

Se logró obtener una señal ECG más limpia y estable gracias a la aplicación de los filtros digitales.

Además, fue posible identificar los picos correspondientes a los latidos del corazón mediante un sistema de detección basado en umbral.

---

## 📌 Conclusiones

El desarrollo de este proyecto permitió integrar conceptos fundamentales de electrónica digital y procesamiento de señales, logrando un sistema funcional de adquisición biomédica en tiempo real.

Se evidenció la importancia del filtrado digital para mejorar la calidad de las señales y facilitar su análisis.

---

## 📷 Evidencia

Las imágenes del montaje, funcionamiento del sistema y resultados obtenidos se encuentran disponibles en el repositorio del proyecto.