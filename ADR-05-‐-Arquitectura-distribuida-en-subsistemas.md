## Estado
Aceptado

## Contexto

El sistema YOVI debe implementar una aplicación web que permita a los usuarios jugar al juego Y, así como un módulo encargado de la lógica del juego.

Además, se establece que:
- el frontend y la API estarán desarrollados en TypeScript  
- la lógica del juego estará implementada en otro lenguaje (Rust)  
- ambos módulos deben comunicarse mediante mensajes JSON en notación YEN  

Esto implica la necesidad de decidir cómo estructurar el sistema a nivel arquitectónico:
- arquitectura monolítica  
- arquitectura distribuida en varios servicios  

---

## Decisión tomada

Se adopta una **arquitectura distribuida basada en subsistemas independientes**, separando el sistema en al menos:

- un servicio principal (aplicación web y API en TypeScript)  
- un servicio de lógica de juego implementado en Rust  

Ambos subsistemas se comunican a través de interfaces bien definidas mediante API REST y mensajes en formato JSON (YEN).

---

## Consecuencias

### Beneficios

- Separación clara de responsabilidades
- Posibilidad de utilizar tecnologías óptimas para cada componente
- Mayor mantenibilidad y modularidad del sistema  
- Escalabilidad independiente de cada subsistema  
- Facilita la reutilización del motor de juego por otros clientes

### Desventajas

- Mayor complejidad en la comunicación entre servicios  
- Necesidad de gestionar latencia y posibles fallos de red  
- Mayor esfuerzo en despliegue y configuración
- Requiere definir contratos de comunicación claros y estables