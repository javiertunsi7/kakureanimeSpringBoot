# 🎬 KakureAnime — VideoClub Backend

API REST para la gestión de un videoclub de anime, desarrollada con **Java Spring Boot** siguiendo la arquitectura **MVC** completa, con acceso a base de datos **MySQL** mediante **Spring Data JPA / Hibernate**.

---

## 📋 Descripción del proyecto

KakureAnime es un backend de videoclub que permite gestionar un catálogo de películas anime. Expone una API REST con operaciones **CRUD completas** (Crear, Leer, Actualizar y Eliminar) sobre una base de datos relacional MySQL, siguiendo el patrón de arquitectura Modelo-Vista-Controlador.

---
## 📸️ Imagenes
Todo el postman funcional

![GET All Movies](images/1.jpg)
![POST Create Movie](images/2.jpg)
![GET Movie By Id](images/3.jpg)
![GET Movies ASC](images/4.jpg)
![PUT Update Movie](images/5.jpg)
![DELETE Movie](images/6.jpg)
![Extra](images/7.jpg)

El Frontend

![Frontend](images/frontend.jpg)
## 🏗️ Arquitectura MVC

```
src/
└── main/
    └── java/
        └── org/example/
            ├── KakureAnime.java              ← Main (punto de entrada)
            ├── controller/
            │   └── MovieController.java      ← Controlador (endpoints REST)
            ├── service/
            │   └── MovieService.java         ← Servicio (lógica de negocio)
            ├── repository/
            │   └── MovieRepository.java      ← Repository (acceso a BD)
            └── model/
                └── Movie.java               ← Modelo (entidad JPA)
└── test/
    └── java/
        └── org/example/
            ├── KakureAnimeTests2.java        ← Test de contexto
            ├── KakureAnimeServiceTest.java   ← Test del main
            ├── controller/
            │   └── MovieControllerTest.java  ← Tests del controlador
            ├── service/
            │   └── MovieServiceTest.java     ← Tests del servicio
            └── repository/
                └── MovieRepositoryTest.java  ← Tests de integración BD
```

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Versión | Uso |
|------------|---------|-----|
| Java | 24 | Lenguaje principal |
| Spring Boot | 4.0.4 | Framework principal |
| Spring Data JPA | — | Acceso a datos / ORM |
| Hibernate | 7.2.7 | Implementación JPA |
| MySQL | 8.0.45 | Base de datos de producción |
| H2 | — | Base de datos en memoria para tests |
| Maven | — | Gestión de dependencias |
| JUnit 5 | — | Tests unitarios e integración |
| Mockito | — | Mocks en tests |
| Apache Tomcat | 11.0.18 | Servidor embebido |

---

## 🗄️ Modelo de datos

### Entidad `Movie`

| Campo | Tipo Java | Tipo MySQL | Descripción |
|-------|-----------|------------|-------------|
| `id` | `int` | INT AUTO_INCREMENT PK | Identificador único |
| `title` | `String` | VARCHAR(255) | Título de la película |
| `year` | `int` | INT | Año de estreno |
| `duration` | `int` | INT | Duración en minutos |
| `genre` | `String` | VARCHAR(255) | Género (Fantasy, Sci-Fi...) |
| `studio` | `String` | VARCHAR(255) | Estudio de animación |
| `rating` | `double` | DOUBLE | Puntuación (0.0 - 10.0) |
| `poster` | `String` | VARCHAR(255) | URL o nombre del póster |
| `synopsis` | `String` | VARCHAR(255) | Sinopsis de la película |

---

## ⚙️ Configuración e instalación

### Requisitos previos

- Java 24+
- Maven
- MySQL 8+
- Node.js + npm (solo para el frontend React)

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/kakure-anime-spring-back.git
cd kakure-anime-spring-back
```

### 2. Crear la base de datos en MySQL

Abre MySQL Workbench o consola y ejecuta:

```sql
CREATE DATABASE kakureanime;
```

La tabla `movies` se crea automáticamente al arrancar la aplicación gracias a `ddl-auto=update`.

### 3. Configurar credenciales

Edita `src/main/resources/application.properties`:

```properties
spring.application.name=kakure-anime-spring-back

spring.datasource.url=jdbc:mysql://localhost:3306/kakureanime
spring.datasource.username=root
spring.datasource.password=TU_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.properties.hibernate.format-sql=true
```

### 4. Arrancar la aplicación

Desde IntelliJ: ejecuta `KakureAnime.java` con el botón ▶️

O desde la terminal:

```bash
./mvnw spring-boot:run
```

Cuando aparezca esta línea en consola, el servidor está listo:

```
Tomcat started on port 8080 (http) with context path '/'
```

---

## 🌐 Endpoints de la API

Base URL: `http://localhost:8080`

| Método | Endpoint | Descripción | Status OK |
|--------|----------|-------------|-----------|
| `GET` | `/movies` | Obtener todas las películas | 200 |
| `GET` | `/movies/{id}` | Obtener película por ID | 200 / 404 |
| `GET` | `/movies/asc` | Obtener películas ordenadas A-Z por título | 200 |
| `POST` | `/movies` | Crear nueva película | 200 |
| `PUT` | `/movies/{id}` | Actualizar película existente | 200 / 404 |
| `DELETE` | `/movies/{id}` | Eliminar película por ID | 200 |

---

## 📬 Ejemplos de uso con Postman

### ➕ POST — Crear película

**URL:** `POST http://localhost:8080/movies`

**Body (raw / JSON):**
```json
{
  "title": "Spirited Away",
  "year": 2001,
  "duration": 125,
  "genre": "Fantasy",
  "studio": "Studio Ghibli",
  "rating": 8.6,
  "poster": "spirited-away.jpg",
  "synopsis": "Chihiro queda atrapada en un mundo de espíritus."
}
```

**Respuesta (200 OK):**
```json
{
  "id": 1,
  "title": "Spirited Away",
  "year": 2001,
  "duration": 125,
  "genre": "Fantasy",
  "studio": "Studio Ghibli",
  "rating": 8.6,
  "poster": "spirited-away.jpg",
  "synopsis": "Chihiro queda atrapada en un mundo de espíritus."
}
```

---

### 📋 GET — Obtener todas las películas

**URL:** `GET http://localhost:8080/movies`

**Respuesta (200 OK):**
```json
[
  {
    "id": 1,
    "title": "Spirited Away",
    "year": 2001,
    ...
  },
  {
    "id": 2,
    "title": "Akira",
    "year": 1988,
    ...
  }
]
```

---

### 🔍 GET — Obtener película por ID

**URL:** `GET http://localhost:8080/movies/1`

**Respuesta (200 OK):** devuelve el objeto de la película.

**Respuesta (404 Not Found):** si el ID no existe.

---

### 🔤 GET — Obtener películas ordenadas A-Z

**URL:** `GET http://localhost:8080/movies/asc`

**Respuesta (200 OK):** lista de películas ordenadas alfabéticamente por título.

---

### ✏️ PUT — Actualizar película

**URL:** `PUT http://localhost:8080/movies/1`

**Body (raw / JSON):**
```json
{
  "title": "Spirited Away",
  "year": 2001,
  "duration": 125,
  "genre": "Fantasy",
  "studio": "Studio Ghibli",
  "rating": 9.0,
  "poster": "spirited-away.jpg",
  "synopsis": "Sinopsis actualizada."
}
```

**Respuesta (200 OK):** objeto actualizado.

**Respuesta (404 Not Found):** si el ID no existe.

---

### 🗑️ DELETE — Eliminar película

**URL:** `DELETE http://localhost:8080/movies/1`

**Respuesta (200 OK):** body vacío — película eliminada correctamente.

---

## 🧪 Tests

El proyecto incluye **3 niveles de testing**:

### Tests unitarios del servicio (`MovieServiceTest`)
Testean la lógica de negocio en `MovieService` usando **Mockito** para simular el repositorio. Cubren todos los métodos: `getAll`, `getMovieById`, `addMovie`, `updateMovie`, `deleteMovie`, `getAllByOrder`.

### Tests del controlador (`MovieControllerTest`)
Testean los endpoints REST usando **MockMvc** sin levantar servidor. Verifican status codes, tipos de contenido y valores JSON de respuesta.

### Tests de integración del repositorio (`MovieRepositoryTest`)
Testean la capa de acceso a datos contra una base de datos **H2 en memoria** (perfil `test`). Verifican operaciones de persistencia y eliminación reales.

### Ejecutar los tests

```bash
./mvnw test
```

---

## 🖥️ Frontend React (Vista)

El frontend consume el endpoint `GET /movies` para listar las películas del videoclub.

Para arrancarlo (con el backend ya en marcha):

```bash
cd kakure-anime-front
npm install
npm start
```

Accesible en: `http://localhost:3000`

---
