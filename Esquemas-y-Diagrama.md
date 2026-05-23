# 1. Esquema de Base de Datos

<img width="1571" height="793" alt="supabase-schema" src="https://github.com/user-attachments/assets/9c4be7dc-6e98-4af4-a9e4-943fe67555c0" />

---

# 1.1 Diagrama Entidad-Relación

La aplicación utiliza una base de datos relacional diseñada para gestionar usuarios, partidas, progreso, roles, logros y elementos del videojuego.

El modelo está organizado en varias entidades principales conectadas mediante claves primarias y foráneas, permitiendo mantener integridad referencial y escalabilidad.

Las tablas principales del sistema son:

- `users`
- `partidas`
- `enemigos`
- `niveles`
- `naves`
- `perfiles`
- `logros`
- `rankings`

Además, el sistema utiliza tablas pivote para gestionar relaciones muchos-a-muchos como permisos, roles, progreso y flotas.

---

# 1.2 Descripción de Entidades

## `users`

Tabla principal de usuarios registrados en la aplicación.

### Campos principales

| Campo | Descripción |
|---|---|
| `name` | Nombre del usuario |
| `email` | Correo electrónico |
| `password` | Contraseña cifrada |
| `avatar_url` | Imagen de perfil |
| `nivel_actual` | Nivel actual alcanzado |

### Relaciones

- Tiene muchas `partidas`
- Tiene muchos `logros`
- Tiene muchas `naves`
- Tiene un `perfil`
- Tiene uno o varios `roles`

---

## `roles`

Define los distintos roles disponibles dentro del sistema.

### Ejemplos

- Administrador
- Moderador
- Jugador

### Relaciones

- Tiene muchos `permisos`
- Puede pertenecer a muchos `users`

---

## `permisos`

Almacena los permisos individuales del sistema.

### Ejemplos

- Crear enemigos
- Editar niveles
- Gestionar usuarios

### Relaciones

- Puede pertenecer a múltiples `roles`

---

## `autorizaciones`

Tabla pivote que relaciona roles y permisos.

### Relaciones

- Pertenece a `roles`
- Pertenece a `permisos`

---

## `asignaciones`

Tabla pivote que relaciona usuarios con roles.

### Relaciones

- Pertenece a `users`
- Pertenece a `roles`

---

## `enemigos`

Contiene los enemigos disponibles en el juego.

### Campos principales

| Campo | Descripción |
|---|---|
| `nombre` | Nombre del enemigo |
| `vida` | Vida total |
| `daño` | Daño que inflige |
| `puntos` | Puntuación otorgada |
| `imagen_url` | Imagen del enemigo |

### Relaciones

- Puede aparecer en múltiples `niveles`

---

## `niveles`

Define los distintos niveles del juego.

### Campos principales

| Campo | Descripción |
|---|---|
| `nombre_nivel` | Nombre del nivel |
| `dificultad` | Nivel de dificultad |
| `fondo_url` | Imagen de fondo |

### Relaciones

- Contiene múltiples `enemigos`

---

## `escalados`

Tabla pivote que relaciona enemigos con niveles.

### Campos principales

| Campo | Descripción |
|---|---|
| `id_nivel` | Nivel asociado |
| `id_enemigo` | Enemigo asociado |
| `cantidad` | Cantidad de enemigos |

---

## `naves`

Contiene las naves jugables disponibles.

### Campos principales

| Campo | Descripción |
|---|---|
| `nombre` | Nombre de la nave |
| `vida` | Vida total |
| `poder_disparo` | Potencia de disparo |
| `cadencia` | Velocidad de disparo |
| `precio` | Precio dentro del juego |
| `avatar_url` | Imagen de la nave |

### Relaciones

- Puede pertenecer a múltiples usuarios

---

## `flotas`

Tabla pivote que relaciona usuarios con las naves que poseen.

### Relaciones

- Pertenece a `users`
- Pertenece a `naves`

---

## `perfiles`

Contiene la configuración personalizada del usuario.

### Campos principales

| Campo | Descripción |
|---|---|
| `idioma` | Idioma seleccionado |
| `tema_visual` | Tema visual |
| `id_nave` | Nave equipada |

### Relaciones

- Pertenece a `users`
- Referencia una `nave`

---

## `partidas`

Registra las partidas jugadas.

### Campos principales

| Campo | Descripción |
|---|---|
| `puntuacion` | Puntuación obtenida |
| `duracion` | Duración de la partida |
| `fecha_partida` | Fecha de la partida |

### Relaciones

- Pertenece a `users`

---

## `rankings`

Guarda las puntuaciones usadas para clasificaciones.

### Campos principales

| Campo | Descripción |
|---|---|
| `id_usuario` | Usuario asociado |
| `puntuacion` | Puntuación registrada |
| `fecha_partida` | Fecha de la puntuación |

---

## `ranking_view`

Vista SQL utilizada para mostrar el ranking ordenado por puntuación.

### Campos principales

| Campo | Descripción |
|---|---|
| `usuario_nombre` | Nombre del usuario |
| `puntuacion` | Puntuación |
| `posicion` | Posición en ranking |

---

## `logros`

Define los logros desbloqueables del juego.

### Campos principales

| Campo | Descripción |
|---|---|
| `nombre` | Nombre del logro |
| `descripcion` | Descripción |
| `url` | Imagen o recurso |

---

## `progresos`

Relaciona usuarios con logros desbloqueados.

### Campos principales

| Campo | Descripción |
|---|---|
| `id_usuario` | Usuario |
| `id_logro` | Logro obtenido |
| `fecha_obtenido` | Fecha de desbloqueo |

### Relaciones

- Pertenece a `users`
- Pertenece a `logros`

---

## `personal_access_tokens`

Tabla generada por Laravel Sanctum para autenticación mediante tokens.

### Uso

- Autenticación API
- Gestión de sesiones
- Tokens personales

---

# 1.3 Relaciones entre Entidades

## Relaciones principales

| Relación | Tipo |
|---|---|
| `users -> partidas` | 1:N |
| `users -> perfiles` | 1:1 |
| `users <-> roles` | N:M |
| `roles <-> permisos` | N:M |
| `users <-> naves` | N:M |
| `users <-> logros` | N:M |
| `niveles <-> enemigos` | N:M |

---

## Explicación de relaciones

### Usuarios y Partidas

Un usuario puede jugar múltiples partidas, pero cada partida pertenece únicamente a un usuario.

### Usuarios y Roles

Un usuario puede tener varios roles y cada rol puede asignarse a varios usuarios.

### Roles y Permisos

Cada rol agrupa distintos permisos del sistema.

### Usuarios y Logros

Los logros se desbloquean mediante la tabla `progresos`.

### Usuarios y Naves

Los usuarios pueden poseer varias naves mediante la tabla `flotas`.

### Niveles y Enemigos

Cada nivel puede contener varios enemigos y un enemigo puede aparecer en múltiples niveles.