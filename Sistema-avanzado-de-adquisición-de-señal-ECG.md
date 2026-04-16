# Trabajo 3 - Sistema avanzado de adquisición y procesamiento de señal ECG

## 📄 Descripción general

En este proyecto se desarrolló un sistema de adquisición de señal biomédica basado en el microcontrolador ESP32, orientado al análisis de señales de electrocardiograma (ECG) en tiempo real.

El sistema permite capturar una señal analógica proveniente de un sensor ECG, digitalizarla mediante el ADC interno del ESP32 y aplicar distintas técnicas de filtrado digital con el fin de mejorar su calidad y facilitar su interpretación.

Adicionalmente, los datos pueden visualizarse en tiempo real y almacenarse para análisis posterior.

---

## 🎯 Objetivo

Diseñar e implementar un sistema capaz de adquirir, procesar y analizar una señal ECG en tiempo real, integrando conceptos clave como:

- Conversión analógica-digital (ADC)
- Frecuencia de muestreo
- Uso de temporizadores hardware
- Procesamiento digital básico de señales

---

## ⚙️ Metodología

### 📥 Adquisición de la señal

La señal ECG es capturada a través de un sensor biomédico conectado al ESP32.  
Se utiliza el ADC interno configurado a 12 bits, lo que permite obtener valores digitales en un rango de 0 a 4095, representando la señal analógica original.

---

### ⏱️ Control de muestreo

La adquisición de datos se realiza mediante un **Timer hardware**, el cual garantiza una frecuencia de muestreo constante de aproximadamente **200 Hz**.

Esto permite una representación adecuada de la señal ECG y asegura el cumplimiento del criterio de Nyquist para este tipo de señales.

---

### 🧠 Procesamiento y filtrado digital

Con el objetivo de mejorar la calidad de la señal, se implementaron tres técnicas de filtrado:

- **Promedio móvil:** reduce variaciones rápidas y suaviza la señal.
- **Mediana:** elimina picos de ruido o interferencias puntuales.
- **Exponencial (IIR):** realiza un suavizado progresivo considerando valores previos.

Los filtros pueden ser configurados por el usuario, permitiendo activarlos de forma individual o combinarlos en cascada para analizar su impacto en la señal.

---

### 🔄 Procesamiento en tiempo real

Cada muestra adquirida es procesada inmediatamente después de su lectura.  
El sistema permite observar la señal tanto en su forma original como filtrada, facilitando la comparación y evaluación del desempeño de los filtros.

---

### 💾 Almacenamiento de datos

Los valores procesados se almacenan en un archivo `.txt` dentro de la memoria del ESP32, lo que permite realizar análisis posteriores en herramientas externas.

---

## 📊 Resultados

Se obtuvo una mejora significativa en la calidad de la señal ECG al aplicar los filtros digitales, logrando una señal más estable y menos afectada por ruido.

Además, mediante el uso de un umbral, se logró identificar de manera básica los picos correspondientes a los latidos del corazón, lo cual evidencia el correcto funcionamiento del sistema.

---

## 📌 Conclusiones

El desarrollo de este proyecto permitió integrar de manera práctica conceptos fundamentales de la electrónica digital y el procesamiento de señales.

Se comprobó la importancia de mantener una frecuencia de muestreo constante, así como el impacto positivo del filtrado digital en la calidad de las señales biomédicas.

Finalmente, se logró implementar un sistema funcional, capaz de adquirir y procesar señales en tiempo real, lo cual representa una base sólida para aplicaciones más avanzadas en el área biomédica.

---

## 🚀 Posibles mejoras

- Implementación de visualización gráfica directa en una interfaz externa  
- Cálculo de frecuencia cardíaca (BPM) en tiempo real  
- Mejora del algoritmo de detección de latidos  
- Integración con plataformas IoT para monitoreo remoto  

---

## 📷 Evidencia

Las imágenes del montaje, pruebas realizadas y resultados obtenidos se encuentran disponibles en el repositorio del proyecto.esultados obtenidos se encuentran disponibles en el repositorio del proyecto.