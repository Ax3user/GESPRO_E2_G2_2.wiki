
# **GESPRO – Gestor de Tareas**
Autores: Jessica Juaristi, Jimena Sandoval, Álvaro Mardóniz, Carlos Herrera, Emmanuel Salazar

Bienvenido a la Wiki del proyecto **GESPRO**, un gestor de tareas desarrollado como práctica académica para comprender:

* Arquitectura cliente–servidor
* APIs REST
* Comunicación frontend–backend
* Metodologías ágiles (Scrum)
* Control de versiones con GitHub

Proyecto desarrollado por el **Equipo 2 – Salón 2**.

---

## **Descripción del Proyecto**

GESPRO es una aplicación web para la **gestión visual de tareas** basada en un tablero tipo Kanban.

Permite:

* Crear y editar tareas
* Visualizar tareas por estado (**TODO, IN PROGRESS, DONE**)
* Asignar responsables
* Estimar tiempo por tarea
* Limitar tareas en progreso (WIP)
* Mantener la información persistente durante la ejecución

El objetivo principal es comprender el flujo completo de una aplicación web moderna y el trabajo iterativo con Scrum.

---

## **Tecnologías Utilizadas**

* **Visual Studio Code** – Editor de código
* **Python** – Backend
* **Flask** – API REST
* **Flask-CORS** – Comunicación entre frontend y backend
* **HTML5** – Estructura del frontend
* **JavaScript** – Lógica y peticiones HTTP
* **GitHub / GitHub Desktop** – Control de versiones
* **ChatGPT** – Apoyo para desarrollo y documentación

---

## **Arquitectura del Sistema**

La aplicación sigue una **arquitectura cliente–servidor**.

### Componentes

* **Frontend (Cliente):** Interfaz web interactiva
* **Backend (Servidor):** API REST desarrollada con Flask

### Flujo general

1. El usuario interactúa con la interfaz
2. El frontend envía solicitudes HTTP (fetch)
3. El backend procesa la información
4. El backend responde en formato JSON
5. El frontend actualiza la vista dinámicamente

---

## **Estructura del Proyecto**

El proyecto se organiza en tres módulos principales:

* **Backend**
* **Frontend**
* **Documentación (Wiki)**

---

## **Backend**

Desarrollado en Python con Flask.

### Archivo principal

* `app.py`

### Funcionalidades

* Configuración del servidor Flask
* Habilitación de CORS
* Gestión de tareas y estados
* Asignación de responsables
* Persistencia de datos en memoria
* Exposición de endpoints REST

### Endpoints implementados

* `GET /health`
* `GET /tasks`
* `POST /tasks`
* `PUT /tasks`

---

## **Frontend**

Desarrollado con HTML5 y JavaScript puro.

### Archivo principal

* `index.html`

### Funcionalidades

* Formulario para crear tareas
* Edición de tareas existentes
* Asignación de responsables
* Visualización por columnas
* Límite de tareas en progreso
* Actualización dinámica del tablero

---

## **API REST**

### `GET /health`

Verifica el estado del backend.

**Respuesta ejemplo:**

```json
{
  "status": "ok",
  "message": "Backend running",
  "tasks_count": 3
}
```

---

## **Instalación y Ejecución**

### Instalación de dependencias

```bash
pip install flask flask-cors
```

### Ejecución del backend

```bash
python app.py
```

### Dirección de ejecución

```
http://127.0.0.1:5000
```

---

## **Metodología de Trabajo (Scrum)**

El desarrollo se realizó utilizando **Scrum**, dividiendo el proyecto en **cinco sprints**:

* **Sprint 1:** Preparación del entorno y herramientas
* **Sprint 2:** Prototipo inicial y estructura base
* **Sprint 3:** Implementación de funcionalidades clave
* **Sprint 4:** Mejoras, correcciones y nuevas funciones
* **Sprint 5:** Refinamiento final, documentación y presentación

Cada sprint entregó un **incremento funcional del producto**.

---

## **Conclusión**

El proyecto **GESPRO** permitió al equipo comprender de forma práctica el desarrollo de una aplicación web completa, desde el backend hasta el frontend, aplicando una arquitectura cliente–servidor y una API REST.

El uso de **Scrum** facilitó un desarrollo iterativo, organizado y adaptable, permitiendo mejorar el producto sprint a sprint. En conjunto, GESPRO cumplió su objetivo como una introducción sólida al desarrollo web, al trabajo colaborativo y al uso de metodologías ágiles en un entorno académico.

---