## 1. Documentación del Proyecto 🌟

### 1.1 Estructura General del Proyecto
Este proyecto está organizado en cuatro componentes principales, cada uno encargado de gestionar un aspecto específico de la aplicación:

- **Usuarios**: Maneja todo lo relacionado con la gestión de usuarios, incluyendo registro, autenticación y administración de perfiles.
- **Contenidos**: Gestiona los contenidos disponibles en la plataforma, como películas, series, música, etc.
- **Calificaciones**: Permite a los usuarios calificar y comentar sobre los contenidos disponibles.
- **Frontend**: Se encarga de la interfaz gráfica de la aplicación, permitiendo a los usuarios interactuar con el sistema de manera intuitiva.

Cada componente sigue una estructura modular y está diseñado para ser fácilmente mantenible.

---

## 2. Componentes Principales

### 2.1 Usuarios 👤
> Responsable de la gestión de usuarios, cubriendo funciones como el registro, autenticación y administración de perfiles.

### 2.2 Contenidos 🎬
> Gestiona los recursos de contenido en la plataforma, incluyendo su almacenamiento, organización y disponibilidad para los usuarios.

### 2.3 Calificaciones ⭐
> Permite a los usuarios interactuar con los contenidos mediante calificaciones y comentarios.

### 2.4 Frontend 🎨
> Se encarga de la interfaz gráfica de la aplicación, facilitando la interacción del usuario con el sistema a través de componentes y páginas web.

---

## 3. Arquitectura de Cada Componente 🛠️

### 3.1 Backend
Cada componente del backend incluye:

- **default_controller.py**: Archivo principal que maneja las solicitudes HTTP entrantes y las rutas definidas en OpenAPI.
- **Módulo CRUD**: Funciones para operar directamente sobre la base de datos (Crear, Leer, Actualizar y Eliminar).
- **Modelos de Base de Datos**: Definiciones de las tablas y relaciones de la base de datos utilizando SQLAlchemy.

#### Detalles de `default_controller.py`
- **Ubicación**: Dentro de cada componente (por ejemplo, `usuarios/default_controller.py`).
- **Función Principal**: Punto de entrada para las solicitudes HTTP dirigidas a ese componente.

#### **Responsabilidades:**
- Validar y procesar las solicitudes entrantes.
- Invocar las funciones apropiadas del módulo CRUD.
- Gestionar las respuestas HTTP, incluyendo códigos de estado y formatos de datos.

#### **Tecnologías Utilizadas:**
- **Connexion**: Mapea rutas y operaciones de OpenAPI a funciones de controlador.
- **Flask**: Maneja la lógica de solicitudes y respuestas HTTP.
- **SQLAlchemy Sessions**: Interactúa con la base de datos dentro del contexto de una sesión.

#### Módulos CRUD
- **Ubicación**: Por componente, nombrados según el dominio (por ejemplo, `CRUD_usuarios.py`).
- **Función Principal**: Lógica de negocio y operaciones directas sobre la base de datos.

#### **Responsabilidades:**
- Realizar operaciones como inserciones, actualizaciones, eliminaciones y consultas.
- Manejar excepciones para garantizar la integridad de los datos.

#### **Tecnologías Utilizadas:**
- **SQLAlchemy ORM**: Mapea objetos Python a tablas de base de datos.
- **Gestión de Sesiones**: Administra transacciones atómicas en la base de datos.

---

### 3.2 Frontend
El componente frontend está desarrollado con React y organiza sus archivos de la siguiente manera:

- **`src/App.js`**: Componente raíz que configura las rutas utilizando React Router y maneja la lógica de autenticación.
- **`src/index.js`**: Punto de entrada de la aplicación.
- **`src/components/Login.js`**: Maneja el inicio de sesión de usuarios.
- **`src/components/Register.js`**: Maneja el registro de nuevos usuarios.
- **`src/components/Contenidos.js`**: Muestra una lista de contenidos disponibles.
- **`src/pages/HomePage.js`**: Página principal después de iniciar sesión.
- **`src/pages/PerfilPage.js`**: Permite al usuario ver y editar su información personal.
- **`src/pages/ContenidoPage.js`**: Muestra detalles específicos de un contenido seleccionado.
- **`src/pages/FavoritosPage.js`**: Presenta una lista de contenidos que el usuario ha marcado como favoritos.
- **`src/services/api.js`**: Centraliza todas las llamadas al backend.
- **`src/config.js`**: Almacena configuraciones y constantes utilizadas en toda la aplicación.

---

## 4. Flujo de Trabajo General 🔄

### 4.1 Etapas Principales
1. **Interacción del Usuario**: El usuario interactúa con la interfaz gráfica proporcionada por el frontend.
2. **Solicitud al Backend**: Las acciones del usuario generan solicitudes HTTP al backend a través de las funciones definidas en `api.js`.
3. **Ruteo con Connexion**: El backend mapea la solicitud a una función en `default_controller.py`.
4. **Procesamiento en `default_controller.py`:**
   - Validación de la solicitud y datos de entrada.
   - Llamada a la función correspondiente en el módulo CRUD.
5. **Operación CRUD:**
   - Ejecución de la lógica de negocio.
   - Interacción con la base de datos mediante SQLAlchemy.
   - Manejo de excepciones.
6. **Respuesta al Frontend**:
   - El backend envía una respuesta HTTP adecuada.
   - El frontend procesa la respuesta y actualiza la interfaz de usuario.

---

## 5. Bases de Datos y Modelos 🗄️

### 5.1 Modelos
Cada componente define sus propios modelos en `models.py`, representando las tablas y relaciones de la base de datos.

### 5.2 Conexión a la Base de Datos y ORM
La conexión a la base de datos se organiza en archivos separados para cada componente:

- **Usuarios**:
  - **Archivo**: `database.py`
  - **Función**: Establece la conexión a la base de datos específica para la gestión de usuarios.
  - **Modelos**: Definidos en `modelsORM.py` utilizando SQLAlchemy ORM.

- **Contenidos y Calificaciones**:
  - **Archivo**: `databaseComponente.py`
  - **Función**: Establece la conexión a la base de datos para contenidos y calificaciones.
  - **Modelos y Lógica**: Implementados en `database_logica.py` utilizando SQLAlchemy ORM.

#### **Ventajas:**
- Simplifica la interacción con la base de datos al mapear las tablas a objetos Python.
- Mejora la seguridad y eficiencia al gestionar transacciones y relaciones de datos.
- Facilita el mantenimiento y la escalabilidad al separar las conexiones y modelos según el componente.

---

## 6. Pruebas Unitarias 🧪

### 6.1 Herramienta Utilizada: PyUnit
Las pruebas unitarias utilizan el marco **PyUnit** para garantizar la funcionalidad de los componentes.

- **Ubicación**: Carpeta `tests` al mismo nivel que `openapi_server`.
- **Archivo de Pruebas**: `test_default_controller.py`.
- **Función**: Verifica la funcionalidad de `default_controller.py` en los componentes de contenidos y calificaciones.

---

### 6.2 Pruebas de Usuarios con Postman
Además de las pruebas unitarias, el componente de **Usuarios** tiene pruebas documentadas y ejecutadas en **Postman**. 

#### **Enlace al Workspace:**
[Postman Workspace - ASEE](https://galactic-sunset-846406.postman.co/workspace/ASEE~268d0f4d-e996-49e4-bbea-0349acca66b5/overview)  
> Ambos profesores de la asignatura han sido invitados a este espacio para poder acceder y visualizar las pruebas realizadas.

#### **Métodos Probados:**
Los métodos de la API probados en Postman incluyen:

- **POST**  
  - Registro de Usuario  
  - Autenticación de Usuario  
  - Crear Perfil  
  - Agregar Método de Pago  
  - Agregar Película a Favoritos  

- **GET**  
  - Obtener Datos de Usuario  
  - Mostrar Películas Favoritas  

- **PUT**  
  - Cambiar Perfil  
  - Modificar Datos de Usuario  

- **DELETE**  
  - Eliminar Usuario  


![Captura de pantalla 2024-11-24 192313](https://github.com/user-attachments/assets/c519e802-ffc4-4498-bad6-7719b3e833c4)

#### **En caso de no poder acceder al enlace adjuntamos fotos:**

![image](https://github.com/user-attachments/assets/95bc52f0-f69d-40e9-b127-f9e00e11c79d)
-Pruebas ejecutadas.
![image](https://github.com/user-attachments/assets/1e64a7f1-1d64-4dd5-8516-af1740cf1d13)
-Prueba individual ejecutada.



#### **Ventajas del Uso de Postman:**
- Permite realizar pruebas de manera rápida y efectiva sobre los endpoints de la API.
- Facilita la documentación de las pruebas para su revisión y replicación.
- Garantiza que los métodos clave del componente de usuarios funcionen correctamente.

---

### 6.3 Beneficios de las Pruebas
- **Fiabilidad**: Aseguran que los componentes funcionen según lo esperado.
- **Detección Temprana**: Ayudan a identificar y corregir errores de manera eficiente.
- **Mantenimiento**: Facilitan la actualización y mejora de los componentes sin introducir fallos.


---

## 7. Tecnologías y Herramientas 🛠️

### Backend:
- **Python 3.x**
- **Flask**: Framework web ligero para manejar solicitudes y respuestas HTTP.
- **Connexion**: Extensión para crear APIs RESTful basadas en OpenAPI.
- **SQLAlchemy**: ORM para interactuar con la base de datos.
- **OpenAPI Specification**: Estandariza rutas, métodos y esquemas de la API.

### Frontend:
- **React**: Biblioteca de JavaScript para construir interfaces de usuario.
- **React Router**: Manejo de rutas en aplicaciones React.
- **JavaScript ES6+**
- **HTML5 y CSS3**

---

## 8. Ventajas de la Estructura 💡

- **Modularidad**: Componentes independientes que facilitan el mantenimiento y escalabilidad.
- **Reutilización de Código**: Patrones y prácticas comunes entre controladores y módulos CRUD.
- **Claridad**: Separación de responsabilidades que mejora la organización y comprensión del proyecto.
- **Experiencia de Usuario Mejorada**: Un frontend robusto proporciona una interfaz intuitiva y amigable.
- **Facilidad de Integración**: Uso de estándares que facilita el trabajo con servicios externos y la generación de documentación automática.




