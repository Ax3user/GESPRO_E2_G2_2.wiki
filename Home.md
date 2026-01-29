
# GESPRO – Gestor de Tareas

Bienvenido a la Wiki del proyecto **GESPRO**, un gestor de tareas desarrollado como práctica académica para comprender:

- Arquitectura cliente-servidor
- APIs REST
- Comunicación frontend-backend
- Control de versiones con GitHub

Proyecto desarrollado por el **Equipo 2 – Salón 2**.

---

## Descripción del Proyecto

GESPRO es una aplicación web sencilla para la gestión de tareas.

Permite:
- Crear tareas
- Listar tareas
- Visualizarlas por estado (TODO, IN_PROGRESS, DONE)

El objetivo principal del proyecto es comprender el flujo completo de una aplicación web moderna, desde el backend hasta el frontend, utilizando tecnologías básicas.

---

## Tecnologías Utilizadas

El desarrollo del proyecto se realizó utilizando herramientas sencillas y ampliamente utilizadas en el desarrollo web:

- **Visual Studio Code (VS Code)** – Editor de código
- **Python** – Lenguaje principal del backend
- **Flask** – Microframework para la API REST
- **Flask-CORS** – Comunicación entre frontend y backend
- **HTML5** – Estructura del frontend
- **JavaScript** – Peticiones HTTP y actualización dinámica
- **GitHub** – Repositorio remoto
- **GitHub Desktop** – Control de versiones
- **ChatGPT** – Apoyo para generación de código y documentación

---

## Arquitectura del Sistema

La aplicación sigue una arquitectura **cliente-servidor**.

### Componentes
- **Frontend (Cliente):** Interfaz web
- **Backend (Servidor):** API REST desarrollada con Flask

### Flujo general
1. El usuario interactúa con la página web
2. El frontend envía solicitudes HTTP usando `fetch`
3. El backend procesa la solicitud
4. El backend responde en formato JSON
5. El frontend actualiza la interfaz

Esta arquitectura permite una clara separación entre la lógica de negocio y la presentación.

---

## Estructura del Proyecto

El proyecto se organiza en tres módulos principales: backend, frontend y documentación.

---

## Backend

El backend está desarrollado en **Python** utilizando **Flask**.

### Archivo principal
- `app.py`

### Funcionalidades
- Configuración inicial del servidor Flask
- Habilitación de CORS con Flask-CORS
- Persistencia de tareas en memoria
- Exposición de endpoints REST

### Endpoints implementados
- `GET /health`
- `GET /tasks`
- `POST /tasks`

---

## Frontend

El frontend está desarrollado con **HTML5 y JavaScript puro**.

### Archivo principal
- `index.html`

### Funcionalidades
- Formulario para crear tareas
- Visualización de tareas por estado
- Comunicación con el backend usando `fetch`
- Actualización dinámica del tablero de tareas

---

## API REST

### GET /health
Permite comprobar que el backend está funcionando correctamente.

**Respuesta ejemplo:**
```json
{
  "status": "ok",
  "message": "Backend running",
  "tasks_count": 3
}
{
  "title": "Nueva tarea",
  "status": "TODO",
  "assigned": "Opcional"
}


---

## 🧠 Regla de oro (para que no vuelva a pasar)

1. Cada bloque se abre con  

Instalación de dependencias
pip install flask flask-cors

Ejecución del backend
python app.py

Dirección de ejecución
http://127.0.0.1:5000


## Conclusión

El desarrollo del proyecto GESPRO permitió al equipo comprender de manera práctica el funcionamiento de una aplicación web basada en una arquitectura cliente-servidor, así como la importancia de la organización, planeación y documentación dentro del desarrollo de software. A través de la implementación de una API REST con Flask y una interfaz web construida con HTML y JavaScript, se logró una comunicación efectiva entre el frontend y el backend.

El trabajo se organizó siguiendo una metodología ágil basada en SCRUM, dividiendo el desarrollo en cinco sprints claramente definidos. En el **Sprint 1**, el equipo se familiarizó con las herramientas de trabajo, incluyendo GitHub, Visual Studio Code y los conceptos básicos de control de versiones. Durante el **Sprint 2**, se generó un proyecto prototipo inicial, estableciendo la estructura general de la página web y del repositorio en GitHub. En el **Sprint 3**, se inició el diseño web oficial y la implementación de funcionalidades clave, aplicando de manera más formal la metodología SCRUM. Posteriormente, en el **Sprint 4**, se enfocó el esfuerzo en la corrección de errores, mejoras al sistema y la creación de la documentación técnica y la Wiki del proyecto. Finalmente, en el **Sprint 5**, se realizó la presentación final, integrando todo el trabajo desarrollado y comunicando los resultados obtenidos.

Este enfoque por sprints permitió un desarrollo progresivo y ordenado, facilitando la detección temprana de errores, la mejora continua y una mejor comprensión del flujo completo de desarrollo. En conjunto, el proyecto GESPRO cumplió su objetivo principal al servir como una introducción sólida al desarrollo de aplicaciones web, al trabajo colaborativo y al uso de metodologías ágiles en un entorno académico.




