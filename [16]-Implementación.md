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

**Ejemplo de transacción**:
```python
try:
    nueva_calificacion = CalificacionDB(
        id_contenido=id_contenido,
        id_usuario=id_usuario,
        puntuacion=puntuacion,
        comentario=comentario,
        fecha=datetime.now()
    )
    db.add(nueva_calificacion)
    db.commit()
    return nueva_calificacion.to_dict()
except Exception as e:
    db.rollback()
    raise e


