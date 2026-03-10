## Estado

Aceptado

## Contexto
El esqueleto proporcionado inicialmente presentaba una estructura dispersa. Para gestionar las peticiones de los clientes (web, bots) hacia los diferentes módulos del juego YOVI, es necesario un punto de entrada único que simplifique la comunicación y la seguridad.

## Decisión
Implementamos un API gateway para centralizar todos los enpoints de la aplicación.

## Consecuencias

- **Beneficios**:
  - **Abstracción y simplificación**: Los servicios que funcionan por detrás son transparentes al cliente, todas las peticiones se realizarán a gateway y este las redirigirá al servicio oportuno.
  - **Seguridad centralizada**: Permite gestionar la autenticación, el filtrado de datos y el control de tráfico en un solo punto.

- **Deventajas**:
  - **Punto único de fallo**: Si el gateway falla, se interrumpe toda la comunicación externa con el juego.
  - **Latencia añadida**: Añadir una capa más en este caso puede incrementar, aunque muy sútilmente, el tiempo de respuesta de la aplicación.