## Estado
Aceptado

## Contexto
El sistema YOVI está compuesto por varios subsistemas distribuidos que se comunican mediante API REST. En este escenario, el gateway actúa como punto de entrada principal para el frontend y para posibles consumidores externos.

Dado que el sistema expone funcionalidades relacionadas con usuarios, partidas, ranking y comunicación con otros servicios, es necesario garantizar que la API pública:
- sea fácil de entender por el equipo de desarrollo
- tenga un contrato claro y consistente
- permita validar rápidamente las operaciones disponibles
- facilite las pruebas manuales y la integración entre subsistemas
- pueda consultarse sin depender únicamente del código fuente

Además, al tratarse de una arquitectura distribuida, también es necesario decidir dónde debe residir la documentación oficial de la API visible para clientes:
- documentar la API en cada servicio por separado
- centralizar la documentación en el gateway como punto de entrada único

---

## Decisión tomada
Se adopta una documentación formal de la API REST pública del sistema en el gateway mediante Swagger/OpenAPI.

El gateway se establece como único punto de entrada documentado para el frontend y para cualquier consumidor externo. Por tanto:

- la documentación oficial de la API se centraliza en este subsistema
- los servicios internos no exponen documentación pública independiente
- el contrato REST visible del sistema queda unificado en un único lugar

La especificación incluye:
- rutas disponibles
- parámetros de entrada
- cuerpos de petición
- formatos de respuesta
- códigos de estado
- ejemplos de uso

---

## Consecuencias

### Beneficios

- Existe un único punto de verdad para la API pública del sistema
- Se evita duplicar o dispersar la documentación entre varios servicios
- Los consumidores externos no necesitan conocer la estructura interna de subsistemas
- Facilita la integración entre frontend, gateway y servicios internos
- Reduce ambigüedades sobre parámetros, respuestas y códigos HTTP
- Mejora la mantenibilidad al disponer de una referencia única de la API
- Permite probar endpoints de forma más sencilla con herramientas compatibles con Swagger/OpenAPI

### Desventajas

- Requiere mantener la documentación sincronizada con la implementación real
- Añade esfuerzo inicial y de mantenimiento en cada cambio de endpoint
- El gateway debe mantenerse alineado con los servicios internos que agrega
- Parte de la complejidad interna puede quedar oculta si no existe documentación técnica complementaria