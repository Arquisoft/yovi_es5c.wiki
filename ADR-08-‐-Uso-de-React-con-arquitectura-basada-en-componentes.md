## Estado
Aceptado

## Contexto

El sistema YOVI necesita una interfaz web moderna para permitir a los usuarios interactuar con la aplicación, incluyendo funcionalidades como autenticación, configuración de partida, visualización del tablero y consulta de información personal o histórica.

Para implementar esta capa frontend, es necesario elegir un enfoque que permita:
- construir interfaces reutilizables y mantenibles
- separar responsabilidades dentro de la capa de presentación
- facilitar la evolución de la aplicación conforme aumenten las pantallas y funcionalidades
- integrarse correctamente con la API REST del sistema
- ofrecer una experiencia de desarrollo adecuada para un equipo que trabaja con TypeScript

Entre las alternativas posibles se encuentran:
- construir el frontend con manipulación manual del DOM
- utilizar un enfoque basado en páginas con poca reutilización
- adoptar una librería de interfaz basada en componentes como React

---

## Decisión tomada

Se adopta React como base para el desarrollo del frontend, siguiendo una arquitectura basada en componentes.

La interfaz se organiza principalmente mediante:
- páginas responsables de la estructura general y la navegación
- componentes reutilizables para formularios, barras de navegación, elementos comunes y partes de interacción
- utilidades y contexto compartido para encapsular comportamiento transversal

Este enfoque permite construir la interfaz mediante composición, favoreciendo la reutilización y separando la lógica de navegación de los elementos reutilizables de presentación e interacción.

En la implementación actual, este modelo ya se aplica en la estructura general del frontend, aunque no de forma completamente homogénea. Existen pantallas que reutilizan correctamente componentes independientes, y otras que todavía concentran una parte importante de la lógica y la presentación en un único archivo. Aun así, la organización general del proyecto sigue este criterio y futuras modificaciones deberán mantenerlo y reforzarlo progresivamente.

Además, React se utiliza en combinación con TypeScript, para mejorar la robustez del código y facilitar el mantenimiento del frontend.

---

## Consecuencias

### Beneficios

- Favorece la reutilización de elementos de interfaz
- Mejora la mantenibilidad del frontend al dividir la UI en piezas bien definidas
- Facilita la evolución de la aplicación a medida que crecen las funcionalidades
- Encaja bien con TypeScript y con un desarrollo modular
- Permite una gestión más clara de la composición de pantallas y vistas
- Hace más sencillo probar componentes de manera aislada
- Proporciona una base razonable para refactorizar progresivamente vistas demasiado grandes

### Desventajas

- Introduce una curva de aprendizaje para quienes no estén familiarizados con React
- Puede aumentar la complejidad inicial frente a soluciones más simples
- Requiere definir buenas prácticas de organización para evitar componentes demasiado acoplados
- Si no se aplica de forma consistente, algunas páginas pueden acumular demasiada lógica y perder parte de las ventajas del enfoque basado en componentes
- La excesiva fragmentación en componentes pequeños también puede dificultar la comprensión si no se mantiene una estructura clara