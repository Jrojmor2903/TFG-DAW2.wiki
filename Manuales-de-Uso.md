# 1. Manual de Usuario

Este apartado describe el funcionamiento general de la aplicación desde la perspectiva del usuario, incluyendo autenticación, navegación, modos de juego y creación de niveles personalizados.

---

## 1.1 Manual en Formato Texto

### Inicio de la Aplicación

Al acceder a la aplicación el usuario visualizará la pantalla principal desde la cual podrá:

- Iniciar sesión
- Registrarse
- Acceder a los modos de juego
- Consultar rankings
- Gestionar su perfil

Dependiendo del rol asignado al usuario, se habilitarán funcionalidades adicionales.

---

### Registro de Usuario

Un usuario nuevo puede registrarse introduciendo:

- Nombre de usuario
- Correo electrónico
- Contraseña

Tras completar el registro:

1. El sistema almacenará los datos.
2. Se creará el perfil del usuario.
3. El usuario podrá iniciar sesión.

---

### Inicio de Sesión

Para autenticarse el usuario deberá introducir:

- Email
- Contraseña

Una vez autenticado:

- Se generará un token de acceso
- El frontend almacenará la sesión
- Se habilitarán rutas protegidas

---

### Navegación Principal

La interfaz principal permite acceder a distintas funcionalidades.

| Sección | Descripción |
|---|---|
| Inicio | Pantalla principal |
| Perfil | Configuración y progreso del usuario |
| Ranking | Clasificación global |
| Modos de juego | Acceso a las modalidades disponibles |
| Crear nivel | Función exclusiva para creadores |

---

### Modos de Juego

Actualmente existen tres modalidades planteadas en el sistema.

| Modo | Estado | Descripción |
|---|---|---|
| Niveles personalizados | Implementado | Permite jugar niveles creados por usuarios |
| Modo historia | Implementado | Progresión clásica mediante niveles |
| Modo infinito | En desarrollo | Supervivencia continua frente a enemigos |

---

### Niveles Personalizados

Este modo permite jugar niveles creados por usuarios con permisos especiales.

#### Características

- Selección personalizada de enemigos
- Configuración de cantidades
- Diferentes niveles de dificultad
- Creación dinámica de contenido

---

### Modo Historia

El usuario avanza por niveles predefinidos aumentando progresivamente la dificultad.

#### Características

- Progresión lineal
- Escalado de enemigos
- Sistema de puntuación
- Incremento de dificultad

---

### Modo Infinito

Modo actualmente en desarrollo.

El objetivo será sobrevivir el mayor tiempo posible frente a oleadas infinitas de enemigos.

---

### Perfil de Usuario

Cada usuario dispone de un perfil personalizado.

#### Funcionalidades

- Selección de nave
- Configuración visual
- Gestión de avatar
- Consulta de estadísticas
- Seguimiento de progreso

---

### Sistema de Ranking

El sistema almacena las puntuaciones obtenidas durante las partidas.

#### Funciones

- Ranking global
- Clasificación automática
- Actualización en tiempo real
- Consulta de posiciones

---

### Creación de Niveles

Existe un rol específico denominado creador de niveles.

Los usuarios con este rol pueden acceder a una interfaz dedicada para diseñar niveles personalizados.

---

#### Proceso de creación

##### 1. Configuración del nivel

El creador introduce:

- Nombre del nivel
- Configuración general
- Fondo visual

---

##### 2. Selección de enemigos

El sistema muestra los enemigos disponibles.

El creador puede:

- Seleccionar enemigos
- Añadir enemigos al nivel
- Eliminar enemigos
- Configurar cantidades

---

##### 3. Configuración de cantidades

Para cada enemigo seleccionado se establece:

- Número de apariciones
- Balance de dificultad

---

##### 4. Guardado del nivel

Al finalizar:

1. El sistema valida la información.
2. Se comprueba autenticación del usuario.
3. El backend almacena el nivel.
4. El nivel pasa a estar disponible en el juego.

---

### Validaciones Implementadas

| Validación | Descripción |
|---|---|
| Nombre obligatorio | El nivel debe tener nombre |
| Enemigos requeridos | Debe existir al menos un enemigo |
| Usuario autenticado | Solo usuarios válidos pueden crear niveles |
| Cantidades mínimas | Cada enemigo debe tener una cantidad válida |

---

### Gestión de Errores

La aplicación incorpora validaciones tanto en frontend como backend.

#### Ejemplos

- Campos obligatorios
- Errores de autenticación
- Sesiones inválidas
- Errores de red
- Datos incorrectos

Los errores se muestran dinámicamente en pantalla para informar al usuario.

---

### Compatibilidad Responsive

La interfaz se adapta a distintos tamaños de pantalla.

#### Compatibilidad

- Ordenadores
- Tablets
- Dispositivos móviles

#### Características

- Diseño responsive
- Navegación adaptable
- Reajuste automático de componentes

---

## 1.2 Manual en Formato Vídeo

[Video Manual](https://youtu.be/hhsY-UWk_lg)

El proyecto incluye un manual en formato vídeo donde se muestra el funcionamiento general de la aplicación y las principales funcionalidades disponibles para el usuario.

### Contenido del vídeo

- Registro e inicio de sesión
- Navegación principal
- Selección de modos de juego
- Sistema de ranking
- Gestión de perfil
- Creación de niveles personalizados
- Ejecución de partidas

### Objetivo

Facilitar el aprendizaje de uso de la aplicación mediante una demostración práctica e interactiva.

---