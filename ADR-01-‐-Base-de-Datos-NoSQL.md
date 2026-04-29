## Estado
Aceptado

## Contexto
El juego de YOVI accesible por los usuarios vía web debe contar con un historial donde se puedan ver reflejadas las partidas de los mismos.
Es por tanto indispensable la persistencia de estos datos, además del propio registro de los usuarios del juego y otros aspectos internos que
requieran ser almacenados. Debe decidirse qué base de datos es más apropiada teniendo en cuenta este contexto.

## Decisión Tomada
Se adopta una base de datos NoSQL orientada a documentos como solución de persistencia principal del sistema.

## Consecuencias

### Beneficios

- Modelo de datos alineado con JSON (notación YEN)
- Mayor flexibilidad ante cambios en el modelo de datos
- Buen rendimiento en operaciones de lectura/escritura frecuentes
- Facilita la evolución del sistema y la incorporación de nuevas funcionalidades

### Desventajas

- Menor soporte para transacciones complejas
- Riesgo de inconsistencias si no se gestiona correctamente desde la lógica de aplicación
- Mayor consumo de memoria en comparación con algunas bases de datos relacionales