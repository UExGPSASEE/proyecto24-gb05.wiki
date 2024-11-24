# 📚 Documentación del Proyecto

## 🌟 Introducción

Este proyecto se centra en la gestión de **calificaciones de contenidos** en una plataforma de streaming. Los usuarios pueden calificar contenidos con puntuaciones y comentarios, y el sistema almacena y recupera estas calificaciones desde una base de datos PostgreSQL.

---

## 🏗️ Estructura del Proyecto

La arquitectura del proyecto está basada en patrones desacoplados y utiliza los siguientes componentes clave:

1. **🎮 Controladores**: Gestionan las solicitudes HTTP y delegan tareas a otros módulos.
   - 📄 Archivo: `default_controller.py`
   - 📦 Librerías: `connexion`, `Flask`

2. **🧠 Lógica de Negocio**: Define las operaciones CRUD (Crear, Leer, Actualizar y Borrar) sobre las calificaciones.
   - 📄 Archivo: `CRUD_calificaciones.py`
   - 📦 Librerías: `SQLAlchemy`, `datetime`

3. **💾 Modelos de Datos**: Representan las estructuras de la base de datos utilizando SQLAlchemy ORM.
   - 📄 Archivo: `databaseCalificaciones.py`
   - 📦 Librerías: `SQLAlchemy`

4. **⚙️ Configuración de Base de Datos**: Configura la conexión con PostgreSQL y define la sesión de la base de datos.
   - 📄 Archivo: `database_logica.py`
   - 📦 Librerías: `SQLAlchemy`

---

## 🚀 Implementación

### 🔧 Controlador Principal

El archivo `default_controller.py` gestiona las solicitudes HTTP y valida la entrada antes de llamar a la lógica de negocio.

**📌 Funciones principales**:
- **`calificar_contenido()`**: Permite a los usuarios calificar un contenido. Valida los datos, llama a la función `agregar_calificacion` y devuelve la respuesta correspondiente.
- **`calificaciones_id_get(id_contenido)`**: Recupera todas las calificaciones de un contenido específico utilizando la función `obtener_calificaciones_por_contenido`.

**🔍 Ejemplo de manejo de errores**:
```python
try:
    # Operaciones con la base de datos
except Exception as e:
    return jsonify({'error': str(e)}), 500
