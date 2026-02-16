## Estado

Aceptado

## Contexto

En un trabajo de desarrollo grupal uno de los puntos críticos es la gestión de código para evitar conflictos/inconsistencias
en el trabajo de los distintos miembros. Por ello es preciso establecer una estrategia o flujo de trabajo a seguir en GitHub.

## Decisión

Decidimos usar una estrategia basada en el modelo "Git Flow", donde se utilizan dos ramas principales 
(generalmente master/main y desarrollo/develop) donde se aportará una vez lleguemos a versiones estables/entregas, 
y otras ramas secundarias (feature) con menor tiempo de visa donde se aportará diaria/semanalmente. *Nuestra adopción de este flujo
de trabajo puede no ser exactamente igual a esto.*

## Consecuencias

- **Beneficios**:
  - **Entorno de Producción protegido**: Al tener una rama main que solo recibe código cuando hay una versión estable o una entrega, nos aseguramos de no introducir errores temporales / código experimental en la rama principal que será desplegada.
  - **Desarrollo paralelo organizado**: Permite que varios miembros trabajen en funcionalidades distintas (ramas feature) sin interferir en la rama develop. Esto facilita que alguien esté arreglando un bug mientras otro implementa una nueva lógica en Rust sin que el código a medio terminar rompa el trabajo del compañero.

- **Deventajas**:
  - **Complejidad de integración e historial**: Este flujo de trabajo producirá un historial de trabajo menos lineal al hacerse muchos merge y bifurcaciones de la rama principal, esto también complicará la resolución de conflictos en ramas semanales complejas.