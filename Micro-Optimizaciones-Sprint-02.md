# ⚙️ Micro-Optimizaciones

## 1. Acceso al Documento

Para más detalles sobre las micro-optimizaciones realizadas, puedes acceder al documento en los siguientes enlaces:

| **Descripción**            | **Enlace**                                                                                     |
|----------------------------|-----------------------------------------------------------------------------------------------|
| 📄 **Ver Documento en Línea**  | [Ver en Línea](https://uniandes-my.sharepoint.com/:w:/g/personal/f_quinteroc_uniandes_edu_co/ETo_ixeKu1FMraYtPBKVAUYB4-Q9GajtyYZMCV0RhZnnHQ?e=S9nqB9)          |
| 📥 **Descargar Documento en PDF** | [Descargar PDF](https://github.com/user-attachments/files/17690406/Detalle.Micro-Optimizaciones.1.pdf)                          |

---

## 2. Resumen de Optimizaciones Implementadas

A continuación, se detalla un resumen de las optimizaciones realizadas durante el desarrollo:

- **Implementación de corrutinas**: Se utilizó corrutinas para la gestión eficiente de tareas asíncronas y concurrentes, reduciendo bloqueos en el hilo principal y mejorando la fluidez general de la aplicación. Las operaciones de red y de acceso a datos ahora se manejan en hilos de entrada/salida.
- **Uso de estructuras de datos con caché**: Se implementó una estrategia híbrida de caché utilizando CacheManager para almacenamiento en memoria y Room para almacenamiento local persistente. Esta combinación permite acceder primero a los datos almacenados localmente, evitando solicitudes de red innecesarias y proporcionando una experiencia de usuario rápida y eficiente, incluso sin conexión a internet.
- **Almacenamiento Local con Room**: Se integró Room como capa de persistencia para almacenar los datos en una base de datos SQLite. 
- **Optimización del manejo de imágenes con Glide**: Utilización de Glide para la carga y almacenamiento en caché de imágenes, lo que mejora notablemente el tiempo de carga y reduce el consumo de recursos gráficos.

### Nota

El documento adjunto proporciona una explicación detallada de las optimizaciones implementadas. La Sección 1 cubre los hallazgos y mejoras relacionadas con las advertencias identificadas por Lint (en desarrollo). La Sección 2 se enfoca en las optimizaciones realizadas mediante el uso de corrutinas para mejorar el manejo de tareas asíncronas. La Sección 3 describe la implementación de estructuras de caché y el uso de Room para almacenamiento persistente, mientras que la Sección 4 detalla las optimizaciones en la carga y manejo de imágenes.

