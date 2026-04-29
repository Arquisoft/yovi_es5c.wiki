## Estado
Aceptado

## Contexto

El sistema YOVI necesita proteger ciertas funcionalidades para que solo estén disponibles a usuarios autenticados.

Al tratarse de una aplicación con frontend y gateway comunicándose mediante API REST, es necesario elegir un mecanismo de autenticación adecuado para este tipo de arquitectura.

Las alternativas consideradas son:
- autenticación basada en sesión
- autenticación basada en cookies con estado
- autenticación basada en tokens JWT

---

## Decisión tomada

Se adopta una **autenticación basada en tokens JWT**.

Tras iniciar sesión correctamente, el cliente recibe un token que debe enviar en las peticiones a recursos protegidos. El `gateway` valida ese token antes de permitir el acceso.

---

## Consecuencias

### ✅ Beneficios

- Encaja bien con una arquitectura distribuida
- Permite autenticar al usuario en cada petición
- Evita depender de sesiones tradicionales en servidor
- Facilita la protección de endpoints privados
- Reduce el estado mantenido en el backend

### ⚠️ Desventajas

- Requiere proteger correctamente el token en el cliente
- Un token comprometido puede usarse hasta su expiración
- Añade complejidad en validación y expiración
- Obliga a definir cuidadosamente la información incluida en el token