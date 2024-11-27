# Pixel 5, nivel de API 30

## **1. Resultados**

### **1.1. Robo**
![image](https://github.com/user-attachments/assets/bd3f866b-e155-48b9-9198-373d9e122446)

- **Duración del rastreo**: La prueba Robo se ejecutó durante un total de 5 minutos y 1 segundo, explorando las vistas y elementos de la aplicación. 
- **Estadísticas de rastreo**:
  - **Acciones simuladas**: Se realizaron **172 interacciones**, incluyendo clics y deslizamientos.
  - **Pantallas visitadas**: Se navegaron **46 pantallas únicas**.

- **Gráfico de rastreo**:  
  Se generó un diagrama que detalla la navegación realizada por la herramienta entre las distintas vistas.

![graficoRastreo_1](https://github.com/user-attachments/assets/6badaeab-1426-42f0-ac6b-f0a835b82671)

---

### **1.2. Capturas de Pantalla**
- Durante la prueba, se capturaron **46 imágenes** de las diferentes pantallas exploradas. A continuación, se detallan las capturas más relevantes. Todas las capturas están disponibles en el siguiente enlace:
  - [Artefactos de Prueba - Capturas de Pantalla](https://console.developers.google.com/storage/browser/test-lab-ffvrysi1xd34q-ip56xj8z47h40/web-build_20241126_jnsa/redfin-30-en_US-portrait)

---

### **1.3. Videos**
- Se generó un video de la ejecución completa:

https://github.com/user-attachments/assets/7014de06-bb45-40e0-ac6b-f43d72c8455c



---

### **1.4. Rendimiento**
- **Rendimiento en el tiempo**:
  - El gráfico de rendimiento muestra un uso eficiente de los recursos, con pequeños picos al cargar elementos dinámicos como imágenes y datos obtenidos de la API.
- **Uso de CPU**:
  - **Máximo**: 13%
  - El uso es eficiente y no muestra signos de saturación en ningún momento.
- **Uso de Memoria**:
  - **Pico**: 410KiB

![image](https://github.com/user-attachments/assets/efa13cfb-6233-4938-bde9-c79901e67ede)

---

## **2. Análisis**

La prueba de exploración reveló un desempeño sólido en términos de cobertura y rendimiento, pero también destacó áreas clave para la mejora. A continuación, se presenta un análisis detallado:

### **Cobertura**
La herramienta logró una buena cobertura de las pantallas y funcionalidades principales de la aplicación.

---

### **Accesibilidad**
Se identificaron dos áreas principales de mejora en la accesibilidad:
- **Tamaño de objetos táctiles**: Algunos elementos interactivos no cumplen con el tamaño mínimo recomendado (48dp x 48dp), lo que puede dificultar su uso, especialmente en dispositivos pequeños.
- **Etiquetas de accesibilidad**: Elementos clave, como botones e imágenes, carecen de etiquetas descriptivas (`contentDescription`), lo que limita su compatibilidad con lectores de pantalla.

> **Impacto**: Estos problemas pueden afectar la experiencia de los usuarios con discapacidades, dificultando la navegación y el entendimiento de los contenidos de la aplicación.

---

### **Rendimiento**
Se puede concluir que el rendimiento general de la aplicación fue eficiente, con un uso controlado de recursos:
- **Uso de CPU**: Se mantuvo en un máximo de **13%**, lo que indica un procesamiento óptimo incluso durante picos de carga.
- **Uso de memoria**: Aunque el promedio fue aceptable, se detectó un pico de **410 KiB** durante la carga de pantallas con alto contenido gráfico. Esto sugiere la posibilidad de optimizar el manejo de recursos, como imágenes o datos cargados dinámicamente.

---
[📊 Resultado Estrategia de Pruebas](Resultado-Estrategia-de-Pruebas-Sprint-03)
