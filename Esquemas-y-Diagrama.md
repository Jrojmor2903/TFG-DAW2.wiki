# 1. Esquema de Base de Datos

<img width="1571" height="793" alt="supabase-schema" src="https://github.com/user-attachments/assets/9c4be7dc-6e98-4af4-a9e4-943fe67555c0" />


## Modo texto

## Table `asignaciones`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `id_user` | `int8` |  |
| `id_rol` | `int8` |  |

## Table `autorizaciones`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `id_rol` | `int8` |  |
| `id_permiso` | `int8` |  |

## Table `cache`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `key` | `varchar` | Primary |
| `value` | `text` |  |
| `expiration` | `int4` |  |

## Table `cache_locks`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `key` | `varchar` | Primary |
| `owner` | `varchar` |  |
| `expiration` | `int4` |  |

## Table `enemigos`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `nombre` | `varchar` |  |
| `vida` | `int4` |  |
| `daño` | `int4` |  |
| `puntos` | `int4` |  |
| `imagen_url` | `varchar` |  Nullable |
| `creado_por` | `int8` |  Nullable |

## Table `escalados`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `id_nivel` | `int8` |  |
| `id_enemigo` | `int8` |  |
| `cantidad` | `int4` |  |

## Table `failed_jobs`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `uuid` | `varchar` |  Unique |
| `connection` | `text` |  |
| `queue` | `text` |  |
| `payload` | `text` |  |
| `exception` | `text` |  |
| `failed_at` | `timestamp` |  |

## Table `flotas`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `user_id` | `int8` |  |
| `nave_id` | `int8` |  |

## Table `job_batches`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `varchar` | Primary |
| `name` | `varchar` |  |
| `total_jobs` | `int4` |  |
| `pending_jobs` | `int4` |  |
| `failed_jobs` | `int4` |  |
| `failed_job_ids` | `text` |  |
| `options` | `text` |  Nullable |
| `cancelled_at` | `int4` |  Nullable |
| `created_at` | `int4` |  |
| `finished_at` | `int4` |  Nullable |

## Table `jobs`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `queue` | `varchar` |  |
| `payload` | `text` |  |
| `attempts` | `int2` |  |
| `reserved_at` | `int4` |  Nullable |
| `available_at` | `int4` |  |
| `created_at` | `int4` |  |

## Table `logros`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `nombre` | `varchar` |  |
| `descripcion` | `text` |  Nullable |
| `url` | `varchar` |  Nullable |

## Table `migrations`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary |
| `migration` | `varchar` |  |
| `batch` | `int4` |  |

## Table `naves`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `nombre` | `varchar` |  |
| `vida` | `int4` |  |
| `poder_disparo` | `int4` |  |
| `cadencia` | `int4` |  |
| `precio` | `int4` |  |
| `avatar_url` | `varchar` |  Nullable |

## Table `niveles`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `nombre_nivel` | `varchar` |  Unique |
| `dificultad` | `varchar` |  |
| `fondo_url` | `varchar` |  Nullable |
| `tipo` | `varchar` |  |
| `id_creador` | `int8` |  Nullable |

## Table `partidas`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `id_usuario` | `int8` |  |
| `puntuacion` | `int8` |  |
| `duracion` | `time` |  |
| `fecha_partida` | `timestamp` |  Nullable |

## Table `password_reset_tokens`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `email` | `varchar` | Primary |
| `token` | `varchar` |  |
| `created_at` | `timestamp` |  Nullable |

## Table `perfiles`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `id_usuario` | `int8` |  Unique |
| `id_nave` | `int8` |  |
| `idioma` | `varchar` |  |
| `tema_visual` | `varchar` |  |

## Table `permisos`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `nombre` | `varchar` |  |
| `created_at` | `timestamp` |  Nullable |
| `updated_at` | `timestamp` |  Nullable |

## Table `personal_access_tokens`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `tokenable_type` | `varchar` |  |
| `tokenable_id` | `int8` |  |
| `name` | `text` |  |
| `token` | `varchar` |  Unique |
| `abilities` | `text` |  Nullable |
| `last_used_at` | `timestamp` |  Nullable |
| `expires_at` | `timestamp` |  Nullable |
| `created_at` | `timestamp` |  Nullable |
| `updated_at` | `timestamp` |  Nullable |

## Table `progresos`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `id_usuario` | `int8` |  |
| `id_logro` | `int8` |  |
| `fecha_obtenido` | `timestamp` |  |

## Table `rankings`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `id_usuario` | `int8` |  |
| `puntuacion` | `int8` |  |
| `fecha_partida` | `timestamp` |  Nullable |

## Table `roles`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `nombre` | `varchar` |  |
| `slug` | `varchar` |  Unique |
| `created_at` | `timestamp` |  Nullable |
| `updated_at` | `timestamp` |  Nullable |

## Table `sessions`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `varchar` | Primary |
| `user_id` | `int8` |  Nullable |
| `ip_address` | `varchar` |  Nullable |
| `user_agent` | `text` |  Nullable |
| `payload` | `text` |  |
| `last_activity` | `int4` |  |

## Table `users`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int8` | Primary |
| `name` | `varchar` |  |
| `email` | `varchar` |  Unique |
| `email_verified_at` | `timestamp` |  Nullable |
| `password` | `varchar` |  |
| `remember_token` | `varchar` |  Nullable |
| `created_at` | `timestamp` |  Nullable |
| `updated_at` | `timestamp` |  Nullable |
| `avatar_url` | `varchar` |  Nullable |
| `nivel_actual` | `int4` |  |
| `deleted_at` | `timestamp` |  Nullable |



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