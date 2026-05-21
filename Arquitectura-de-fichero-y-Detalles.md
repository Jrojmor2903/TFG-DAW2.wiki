# 1. Arquitectura de Ficheros

La aplicación está dividida en varias capas independientes para facilitar el mantenimiento, la escalabilidad y la separación de responsabilidades.

<details>
<summary><b>Árbol de ficheros</b></summary>

| Componente | Descripción | Enlace |
|---|---|---|
| `frontend` | Interfaz gráfica del videojuego desarrollada en React | [Ver carpeta](../tree/main/frontend) |
| `backend` | API REST y lógica del sistema desarrollada en Laravel | [Ver carpeta](../tree/main/backend) |
| `docker` | Configuración de contenedores y entorno de desarrollo | [Ver carpeta](../tree/main/docker) |

</details>

---

## 1.1 Estructura General

El proyecto sigue una arquitectura cliente-servidor separando frontend y backend en módulos independientes.

### Componentes principales

- **Frontend**
  - Interfaz de usuario
  - Renderizado del juego
  - Gestión de estados
  - Comunicación con API

- **Backend**
  - Lógica de negocio
  - Autenticación
  - Gestión de base de datos
  - Sistema de permisos

- **Docker**
  - Contenedores de desarrollo
  - Configuración del entorno
  - Servicios auxiliares

---

# 2. Detalles Técnicos Relevantes

---

# 2.1 Centralización de Endpoints

La aplicación utiliza una arquitectura centralizada para las peticiones HTTP hacia la API, permitiendo mantener una gestión unificada de rutas, autenticación y control de errores.

## Objetivos

- Evitar duplicación de código
- Facilitar mantenimiento
- Centralizar configuración de la API
- Gestionar tokens automáticamente

## Implementación

Se utiliza una instancia personalizada de Axios para configurar:

- URL base de la API
- Headers globales
- Token Bearer
- Manejo de errores
- Interceptores de peticiones y respuestas

## Ventajas

- Código más limpio
- Escalabilidad
- Reutilización de llamadas HTTP
- Mayor seguridad

### Ejemplo

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: "http://localhost:8000/api",
});

api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});

export default api;
```

---

# 2.2 Persistencia de Datos

La persistencia de datos se realiza mediante una base de datos MySQL conectada a Laravel utilizando Eloquent ORM.

## Tecnologías utilizadas

- MySQL
- Laravel Eloquent
- Migraciones
- Seeders

## Características

- Persistencia de usuarios
- Guardado de partidas
- Sistema de ranking
- Progreso de logros
- Gestión de inventario y flotas

## Migraciones

Laravel permite versionar la estructura de la base de datos mediante migraciones.

### Ejemplo

```php
Schema::create('partidas', function (Blueprint $table) {
    $table->id();
    $table->foreignId('id_usuario');
    $table->bigInteger('puntuacion');
    $table->time('duracion');
    $table->timestamp('fecha_partida');
});
```

---

# 2.3 Fetching de Datos

La obtención de datos desde el frontend se realiza mediante llamadas asíncronas a la API REST utilizando React y Axios.

## Características

- Peticiones asíncronas
- Actualización dinámica
- Gestión de estados
- Manejo de errores
- Separación de lógica

## Métodos utilizados

- `GET`
- `POST`
- `PUT`
- `DELETE`

## Ejemplo

```javascript
async function getRanking() {
  try {
    const res = await api.get("/ranking");

    setRanking(res.data);
  } catch (err) {
    console.error(err);
  }
}
```

---

# 2.4 Actualización en Tiempo Real

La aplicación implementa actualización dinámica de información en determinadas secciones sin necesidad de recargar la página.

## Casos de uso

- Ranking global
- Perfil de usuario
- Cambios de nivel
- Logros desbloqueados
- Datos de partidas

## Estrategias utilizadas

- Actualización de estado con React
- Hooks (`useEffect`, `useState`, `useContext`)
- Re-renderizado automático
- Sincronización con API

## Ejemplo

```javascript
setUser(prev => ({
  ...prev,
  nivel_actual: newLevel
}));
```

---

# 2.5 Autenticación y Seguridad

La autenticación se realiza mediante Laravel Sanctum utilizando tokens Bearer para proteger las rutas privadas de la API.

## Características de seguridad

- Autenticación basada en tokens
- Contraseñas cifradas
- Middleware de protección
- Verificación de email
- Control de acceso por roles y permisos

## Tecnologías utilizadas

- Laravel Sanctum
- Middleware `auth:sanctum`
- Hashing de contraseñas
- Policies y Gates

## Flujo de autenticación

1. El usuario inicia sesión.
2. Laravel genera un token.
3. El frontend almacena el token.
4. Cada petición incluye el token Bearer.
5. El backend valida autenticación y permisos.

## Ejemplo de cabecera

```http
Authorization: Bearer TOKEN
```

---

# 2.6 Gestión de Imágenes

El sistema permite gestionar imágenes de usuarios, enemigos, fondos y naves.

## Tipos de imágenes

- Avatar de usuario
- Fondos de niveles
- Sprites de enemigos
- Naves jugables

## Estrategia utilizada

Las imágenes se almacenan mediante URLs guardadas y subidas a un bucket de supabase.

## Ventajas

- Reducción de carga en la base de datos
- Fácil escalabilidad
- Compatibilidad con almacenamiento externo
- Mejor rendimiento

## Campos utilizados

| Tabla | Campo |
|---|---|
| `users` | `avatar_url` |
| `enemigos` | `imagen_url` |
| `niveles` | `fondo_url` |
| `naves` | `avatar_url` |
