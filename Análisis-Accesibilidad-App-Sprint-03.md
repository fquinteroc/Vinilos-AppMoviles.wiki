# Informe de Accesibilidad 🔍
> Este reporte contiene el análisis de accesibilidad realizado utilizando la herramienta de pruebas de accesibilidad de Android.

## Problemas Detectados y Soluciones Implementadas

### 1. **Mejoras en la accesibilidad de las imágenes**: 
Implementación de la propiedad contentDescription la cual permite que herramientas como lectores de pantalla proporcionen información útil sobre la imagen, lo cual es esencial para usuarios con discapacidades visuales.

---

### 2. **Contraste insuficiente en los títulos de la barra de navegación inferior:**
- **Problema:** Los títulos de las opciones (`Álbumes`, `Artistas`, `Coleccionistas` y `Cerrar sesión`) no tenían un contraste adecuado en ciertos estados.
- **Solución Implementada:**
  - Se creó un selector de íconos (`bottom_nav_icon_selector.xml`) para que el ícono cambie de color al seleccionarlo (de blanco a negro).
  - El color de los títulos se configuró para que siempre sean blancos, asegurando legibilidad sobre fondos oscuros.

---

### 3. **Tamaño insuficiente del botón de agregar canción**
- **Problema:** El botón Agregar Canción (+) no cumplía con el tamaño mínimo recomendado de 48dp x 48dp para áreas táctiles.
- **Solución Implementada:**
  - Se incrementaron las dimensiones del botón a `48dp x 48dp`.
  - Se añadió un `padding` de 4dp para mantener una apariencia visual coherente.

---

### 4. **Contraste en los títulos de las páginas de detalle**
- **Problema:** Los títulos de las páginas de detalle (`Artista`, `Álbum` y `Coleccionista`) no cumplían con los estándares de contraste.
- **Solución Implementada:**
  - Se ajustaron los colores de los títulos mejorando la legibilidad.

---

### 5. **Adaptabilidad del texto y mejoras de diseño**
- **Problema:** Algunos textos en pantalla del `login` no se adaptaban correctamente a dispositivos con configuraciones personalizadas o tamaños de pantalla diferentes.
- **Solución Implementada:**
  - En los `TextView`, se cambió el ancho de `wrap_content` a `match_parent` para que el texto se ajuste al ancho disponible.
  - Los botones con ancho fijo (`250dp`) se reemplazaron con `match_parent`, garantizando una mejor adaptabilidad en diferentes dispositivos.

---

## Comparación Análisis AccessibilityScanner: Antes y Después

| Antes                                                                 | Después                                                               |
|----------------------------------------------------------------------|----------------------------------------------------------------------|
| ![Antes](https://github.com/user-attachments/assets/c1835a15-f0ab-4a3f-9ee2-e9b4a7349218) | ![Después](https://github.com/user-attachments/assets/89b56b8a-3719-4ba3-b261-2d6be1d6d07d) |
| ![Antes](https://github.com/user-attachments/assets/9b8df93a-a251-4b29-a33f-cd1c15132daa) | ![Después](https://github.com/user-attachments/assets/f050abaa-488e-468c-92d5-6c421addd7b5) |
| ![Antes](https://github.com/user-attachments/assets/0e5dc445-5296-47ab-b7b7-55708dffbf9d) | ![Después](https://github.com/user-attachments/assets/89b56b8a-3719-4ba3-b261-2d6be1d6d07d) |
| ![Antes](https://github.com/user-attachments/assets/78e16b35-e129-4f1c-9ea2-a517c408e7f2) | ![Después](https://github.com/user-attachments/assets/3502326c-f3c4-4555-b90b-f16c10d09a95) |
| ![Antes](https://github.com/user-attachments/assets/b3439d6d-96c2-4351-ae4f-f5566231f4fd) | ![Después](https://github.com/user-attachments/assets/89b56b8a-3719-4ba3-b261-2d6be1d6d07d) |
| ![Antes](https://github.com/user-attachments/assets/2ed7df00-6728-4c13-a9c1-b729bb1f6d98) | ![Después](https://github.com/user-attachments/assets/5e128a62-695a-409d-af82-9b1ddfc9294f) |
| ![Antes](https://github.com/user-attachments/assets/61b75c3e-ccbe-43fe-97ec-342a98a202c4) | ![Después](https://github.com/user-attachments/assets/e5483844-ae38-480f-b183-087d1c74c28b) |

---
