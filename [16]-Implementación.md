# 📚 Documentación del Proyecto

## 🌟 Introducción

Este proyecto se centra en la gestión de **calificaciones de contenidos** en una plataforma de streaming. Los usuarios pueden calificar contenidos con puntuaciones y comentarios. El sistema está diseñado con una estructura modular que separa responsabilidades y utiliza PostgreSQL como base de datos principal.

---

## 🏗️ Estructura del Proyecto

La estructura del proyecto está organizada para garantizar una clara separación de responsabilidades y facilitar el mantenimiento. A continuación, se detalla la organización de archivos y carpetas:


### 🧩 Componentes Clave

1. **🎮 Controladores**
   - **Ubicación**: `default_controller.py`
   - **Rol**: Manejan las solicitudes HTTP y validan los datos recibidos antes de delegar las operaciones a la lógica de negocio.
   - **Tecnologías**: `connexion`, `Flask`

2. **🧠 Lógica de Negocio**
   - **Ubicación**: `CRUD_calificaciones.py`
   - **Rol**: Define las operaciones CRUD (Crear, Leer, Actualizar, Borrar) para gestionar las calificaciones.
   - **Tecnologías**: `SQLAlchemy`

3. **💾 Modelos de Datos**
   - **Ubicación**: `databaseCalificaciones.py`
   - **Rol**: Representan la estructura de la base de datos PostgreSQL utilizando SQLAlchemy ORM.
   - **Tecnologías**: `SQLAlchemy`

4. **⚙️ Configuración de la Base de Datos**
   - **Ubicación**: `database_logica.py`
   - **Rol**: Configura la conexión a PostgreSQL y define el motor y las sesiones de la base de datos.
   - **Tecnologías**: `SQLAlchemy`

---

## 📂 Desglose por Archivo

### 📄 `default_controller.py`

**Descripción**: Archivo principal para los controladores. Gestiona las solicitudes HTTP, valida los datos y responde al cliente. 

**Funciones principales**:
- **`calificar_contenido()`**:
  - Recibe los datos de calificación de un contenido.
  - Valida los campos obligatorios: `idContenido`, `idUsuario`, `puntuacion`.
  - Llama a la lógica de negocio para almacenar la calificación en la base de datos.
  - Retorna una respuesta con el resultado.

- **`calificaciones_id_get(id_contenido)`**:
  - Recupera todas las calificaciones asociadas a un contenido específico.
  - Devuelve un mensaje si no hay calificaciones disponibles.

---

### 📄 `CRUD_calificaciones.py`

**Descripción**: Contiene la lógica de negocio para las operaciones CRUD de las calificaciones. Interactúa con los modelos y la base de datos.

**Funciones principales**:
- **`obtener_calificaciones_por_contenido`**:
  - Recupera todas las calificaciones relacionadas con un contenido dado.
  - Devuelve los datos en formato de diccionario para facilitar la serialización.

- **`agregar_calificacion`**:
  - Crea una nueva calificación en la base de datos.
  - Gestiona transacciones para garantizar la integridad de los datos.

📄 databaseCalificaciones.py
Descripción
Este archivo define el modelo de datos Calificacion, que representa la estructura de la tabla calificaciones en PostgreSQL. Utiliza SQLAlchemy ORM para mapear la tabla a una clase Python.

📌 Componentes principales
Clase Calificacion
Representa la tabla calificaciones.
Define los campos, tipos de datos y restricciones.
Incluye un método auxiliar para convertir objetos en diccionarios.
Configuración de la Base de Datos
Define el motor para interactuar con PostgreSQL.
Configura las tablas y genera la base de datos si no existe.

📄 database_logica.py
Descripción
Este archivo configura la conexión con PostgreSQL y define herramientas para interactuar con la base de datos, como el motor y las sesiones.

📌 Componentes principales
DATABASE_URL: Cadena de conexión que contiene las credenciales y la ubicación de la base de datos PostgreSQL.
Motor de Base de Datos: Utiliza SQLAlchemy para conectarse a la base de datos y manejar transacciones.
Sesiones: Proporciona una clase de sesión para gestionar interacciones seguras con la base de datos.

