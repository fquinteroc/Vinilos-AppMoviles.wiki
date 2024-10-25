# Estrategia de Pruebas para la Iteración (E2E manuales y basadas en API)

## 1. Tipos de Pruebas a Implementar Pruebas End-to-End (E2E) 

* Estas pruebas simulan la experiencia completa de usuario en la app móvil. Nos aseguraremos de que los flujos desde la consulta del catálogo hasta la creación de álbumes y la asociación de tracks funcionen correctamente.

* Pruebas basadas en API: Pruebas centradas en validar la integración con la API REST, asegurando que cada llamada devuelve los datos esperados y cumple los requisitos de cada historia de usuario.

## 2. Estrategia de Pruebas E2E Manuales

Definición de escenarios:
* Sprint 1 (HU01 y HU02): Casos de prueba para la consulta del catálogo de álbumes y detalles de cada álbum. Verificar que la app muestra los datos de manera correcta, cargue la información de la API y que la experiencia de usuario sea fluida.

* Sprint 2 (HU03, HU04 y HU05): Pruebas que validen la consulta del listado de artistas, detalles de artistas, y listado de coleccionistas. Aquí es clave verificar la carga y presentación de datos, así como posibles filtrados y búsquedas.

* Sprint 3 (HU06, HU07 y HU08): Validación de funcionalidades relacionadas con la creación de álbumes, consulta detallada de coleccionistas y asociación de tracks con un álbum.

Escenarios de errores y validaciones: Asegurar que la aplicación muestra mensajes de error claros en caso de que la API devuelva datos incompletos o falle.

Pruebas de UX/UI: Dado que es una aplicación móvil, realizar pruebas para asegurar que los elementos de la interfaz sean accesibles y adaptativos para distintas resoluciones y tamaños de pantalla.


## 2.1 Escenarios de Pruebas E2E Manuales

| HU  | Descripción |
|----| --------|
| HU001 | [Consultar catálogo de álbumes](Escenario-1-HU001)  |
| HU002 | [Consultar la información detallada de un álbum](Escenari-1-HU002) |
 
## 3. Pruebas Basadas en API

Pruebas para cada HU:

* HU01 y HU02: Validar el catálogo de álbumes y detalles de un álbum individual. Los casos de prueba deben verificar que la API devuelve los datos completos, en el formato correcto, y que la app maneja la paginación y la latencia adecuadamente.

* HU03 a HU05: Validar que la API provea listados de artistas y coleccionistas con detalles específicos.

* HU06 a HU08: Crear y asociar álbumes y tracks, garantizando que se cumplen los criterios de aceptación y que las operaciones de creación y actualización funcionen correctamente.

* Automatización de pruebas: Usar Postman para la automatización de pruebas de API, cubriendo validaciones de campos requeridos, formatos de datos, y asegurando respuesta en tiempos aceptables.
* Pruebas de rendimiento de la API: Verificar el tiempo de respuesta de las peticiones y la estabilidad en condiciones de alta concurrencia.

## 4. Automatización de Pruebas para la Aplicación Móvil

* Espresso: Herramienta para automatizar casos E2E en Android, especialmente para validar que los flujos de navegación funcionan correctamente.

* Retrofit y MockWebServer: En Kotlin, podemos utilizar MockWebServer para simular respuestas de la API en pruebas locales, asegurando que la app reacciona correctamente frente a diferentes escenarios de respuesta y latencias.