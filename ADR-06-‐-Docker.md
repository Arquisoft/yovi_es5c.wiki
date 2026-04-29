## Estado

Aceptado

## Contexto

El sistema requiere una forma sencilla y automatizable de desplegar los servicios. Además, es importante que, ante fallos el sistema pueda recuperarse rápidamente.

## Decisión

Se decide utilizar Docker para el despliegue de los servicios.

## Consecuencias

- **Beneficios**:
  - **Recuperación Rápida**: Ante un fallo crítico, el sistema puede reiniciar el contenedor desde una imagen "limpia"
  - **Aislamiento**: Cada servicio corre en su propio entorno aislado, evitando conflictos de dependencias entre diferentes partes del sistema.


- **Deventajas**:
  - **Curva de aprendizaje**: requiere que el equipo domine conceptos que no hemos aprendido con anterioridad.
