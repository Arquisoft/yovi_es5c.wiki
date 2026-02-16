## Estado

Aceptado

## Contexto

El juego de YOVI accesible por los usuarios vía web debe contar con un historial donde se puedan ver reflejadas las partidas de los mismos.
Es por tanto indispensable la persistencia de estos datos, además del propio registro de los usuarios del juego y otros aspectos internos que
requieran ser almacenados. Debe decidirse qué base de datos es más apropiada teniendo en cuenta este contexto.

## Decisión Tomada
Utilizaremos MongoDB como base de datos para la aplicación por su sencillez, compatibilidad con restricciones de Notación (JSON), Docker, y por ajustarse correctamente a los tipos de datos a almacenar, en algunos casos flexibles. Otro punto a favor es la familiaridad que los miembros del equipo tenemos con la misma.
## Consecuencias

- **Beneficios**:
  - **Optimizada para JSON**: Una de las restricciones de la aplicación es la comunicación de módulos mediante notación YEN (JSON). Al ser MongoDB una base de datos documental que trata la información en formato JSON, resulta idónea para este fin.
  - **Flexibilidad**: Otra restricción es que el tamaño del tablero del juego debe ser variable, utilizar una base de datos NoSQL siempre nos ofrecerá más flexibilidad que una BDD relacional tradicional.
  - **Velocidad**: Al tratarse de un juego online donde bots harán operaciones de lectura/escritura constantemente durante una partida, se requiere una base de datos que ofrezca baja latencia para este tipo de consultas, MongoDB ofrece gran rendimiento al respecto.
  - **Escalabilidad**: El juego puede recibir mejoras y añadir nuevos modos de juegos que se presentan como requisitos opcionales. MongoDB es lo suficientemente flexible para este fin frente a BDD no relacionales u otro tipo de BDD NoSQL.
  - **Familiaridad**: MongoDB es prácticamente un estándar en el mundo de las bases de datos no relacionales, su curva de aprendizaje es poco pronunciada. Además de esto, parte de los miembros del equipo ya cuentan con experiencia con ella.

- **Deventajas**:
  - **Consistencia de Transacciones / ACID**: La gestión de transacciones es uno de los puntos débiles de las BDD no relacionales, hay un riesgo de inconsistencia al hacer una transacción (como guardar una partida y actualizar las estadísticas del usuario), y las transacciones en MongoDB son más complejas de manejar.
  - **Consumo de memoria**: MongoDB consume bastante memoria RAM, lo que podría suponer un problema a la hora de desplegarse.