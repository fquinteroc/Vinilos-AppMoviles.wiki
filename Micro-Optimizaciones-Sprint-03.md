# ⚙️ Micro-Optimizaciones

## 1. Acceso al Documento

Para más detalles sobre las micro-optimizaciones realizadas, puedes acceder al documento en los siguientes enlaces:

| **Descripción**            | **Enlace**                                                                                     |
|----------------------------|-----------------------------------------------------------------------------------------------|
| 📄 **Ver Documento en Línea**  | [Ver en Línea](https://uniandes-my.sharepoint.com/:w:/g/personal/f_quinteroc_uniandes_edu_co/ETu_4hEoodNKu2TJbXEeMosB1hXQw4HI1nEOXR_QJtEOrg?e=Ndxo0E)          |
| 📥 **Descargar Documento en PDF** | [Descargar PDF](https://github.com/user-attachments/files/17881155/Detalle.Micro-Optimizaciones-Sprint3.pdf)                        |


---
## 2. Resumen de Micro-Optimizaciones Realizadas
Tras ejecutar la herramienta Lint de Android, se detectaron varios warnings de rendimiento que fueron abordados y corregidos. Las principales optimizaciones realizadas fueron:

- **Migración de KAPT a KSP**: Se reemplazó KAPT por KSP para el procesamiento de anotaciones, específicamente para Room. Se eliminó el plugin kotlin-kapt y se actualizó el archivo build.gradle para utilizar ksp. Esta migración puede reducir significativamente el tiempo de compilación y mejorar la eficiencia general del proyecto.
- **Optimización del Adaptador de RecyclerView con DiffUtil**: Se eliminó el uso de notifyDataSetChanged() en el adaptador y se implementó ListAdapter junto con DiffUtil. Esto permite manejar de forma más eficiente las actualizaciones de la lista de álbumes, evitando el redibujado completo de la lista. Como resultado, se obtienen actualizaciones más fluidas, eficientes y se reduce el consumo de recursos al actualizar solo los elementos modificados.
- **Reducción de Overdraw en la Interfaz de Usuario**: Se optimizó el diseño eliminando fondos innecesarios para minimizar el problema de overdraw, donde múltiples capas de fondo se dibujan sin necesidad, afectando el rendimiento gráfico. Esta optimización se traduce en un menor uso de GPU, reduciendo la carga gráfica y mejorando la fluidez de la interfaz.
- **Eliminación de Archivos No Utilizados**: Se identificaron y eliminaron archivos que no estaban siendo utilizados en el proyecto, reduciendo el tamaño del código base y facilitando su mantenimiento.
## 3. Resumen de Optimizaciones Implementadas

A continuación, se detalla un resumen de las optimizaciones realizadas durante el desarrollo:

- **Implementación de corrutinas**: Se utilizó corrutinas para la gestión eficiente de tareas asíncronas y concurrentes, reduciendo bloqueos en el hilo principal y mejorando la fluidez general de la aplicación. Las operaciones de red y de acceso a datos ahora se manejan en hilos de entrada/salida.
- **Uso de estructuras de datos con caché**: Se implementó una estrategia híbrida de caché utilizando CacheManager para almacenamiento en memoria y Room para almacenamiento local persistente. Esta combinación permite acceder primero a los datos almacenados localmente, evitando solicitudes de red innecesarias y proporcionando una experiencia de usuario rápida y eficiente, incluso sin conexión a internet.
- **Almacenamiento Local con Room**: Se integró Room como capa de persistencia para almacenar los datos en una base de datos SQLite. 
- **Optimización del manejo de imágenes con Glide**: Utilización de Glide para la carga y almacenamiento en caché de imágenes, lo que mejora notablemente el tiempo de carga y reduce el consumo de recursos gráficos.

### Nota

El documento adjunto proporciona una explicación detallada de las optimizaciones implementadas. La Sección 1 cubre los hallazgos y mejoras relacionadas con las advertencias identificadas por Lint (en desarrollo). La Sección 2 se enfoca en las optimizaciones realizadas mediante el uso de corrutinas para mejorar el manejo de tareas asíncronas. La Sección 3 describe la implementación de estructuras de caché y el uso de Room para almacenamiento persistente, mientras que la Sección 4 detalla las optimizaciones en la carga y manejo de imágenes.

