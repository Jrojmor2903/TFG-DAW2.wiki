# 1. Arquitectura y Tecnologías

La aplicación sigue una arquitectura cliente-servidor basada en una API REST, separando completamente frontend y backend para mejorar la escalabilidad, mantenibilidad y organización del proyecto.

---

## 1.1 Frontend

El frontend está desarrollado como una aplicación SPA (Single Page Application) encargada de la interfaz visual del juego y la interacción con la API.

### Framework

- React

### Lenguaje

- JavaScript (JSX)

### Librerías principales

| Librería | Uso |
|---|---|
| `React Router` | Navegación entre páginas |
| `Axios` | Peticiones HTTP a la API |
| `TailwindCSS` | Estilos y diseño responsive |
| `Context API` | Gestión global de estado |
| `Vite` | Entorno de desarrollo y compilación |

### Funcionalidades principales

- Sistema de autenticación
- Gestión de perfiles
- Ranking online
- Renderizado del juego
- Actualización dinámica de datos

---

## 1.2 Backend

El backend funciona como una API REST encargada de la lógica de negocio, autenticación y persistencia de datos.

### Tecnología

- Laravel

### Base de datos

- Supabase

### ORM

- Eloquent ORM

### Funcionalidades principales

- Gestión de usuarios
- Sistema de roles y permisos
- Control de partidas
- Gestión de logros
- Ranking global
- API autenticada mediante tokens

### Tecnologías complementarias

| Tecnología | Uso |
|---|---|
| `Laravel Sanctum` | Autenticación API |
| `Composer` | Gestión de dependencias PHP |
| `Artisan` | Herramientas CLI de Laravel |

---

## 1.3 Despliegue

El proyecto está preparado para ejecutarse mediante contenedores Docker facilitando la portabilidad y configuración del entorno.

### Infraestructura

- Arquitectura cliente-servidor
- API REST
- Contenedores independientes

### Herramientas de despliegue

| Herramienta | Uso |
|---|---|
| `Docker` | Contenedorización |
| `Docker Compose` | Orquestación de servicios |
| `Nginx` | Servidor web |
| `Supabase` | Base de datos |
| `Vercel` | Despliegue de FrontEnd |
| `Render` | Despliegue de BackEnd |

### Contenedores

El sistema utiliza varios contenedores independientes:

- Frontend
- Backend Laravel
- Base de datos MySQL
- Servidor Nginx


### Ventajas del despliegue

- Fácil instalación
- Portabilidad
- Entornos reproducibles
- Separación de servicios
- Escalabilidad

---

