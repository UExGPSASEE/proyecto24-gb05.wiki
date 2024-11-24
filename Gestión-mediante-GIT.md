# 📚 Documentación del Proyecto - Gestión mediante GIT

## 📝 Índice
1. [📖 Introducción](#📖-introducción)
2. [🔑 Conceptos Básicos de Git](#🔑-conceptos-básicos-de-git)
   - ✅ ¿Qué es Git?
   - ✅ Repositorios
   - ✅ Commits
   - ✅ Branches
   - ✅ Tags
3. [📂 Estructura del Repositorio](#📂-estructura-del-repositorio)
   - 🗂 Directorios Principales
   - 🛠 Archivos Esenciales (.gitignore, README.md, etc.)
4. [🎯 Propósito de cada repositorio](#🎯-propósito-de-cada-repositorio)

---

## 📖 Introducción

La introducción proporciona el contexto del uso de Git en el proyecto, explica sus beneficios y cómo se integra en el flujo de trabajo de desarrollo.

### ✨ Propósito del Proyecto
Explicación clara del objetivo del proyecto y cómo Git ayuda a alcanzarlo. Por ejemplo:

> **"Este proyecto busca desarrollar una aplicación de gestión de tareas. Git se utiliza para garantizar un control preciso del código, una colaboración eficiente y un historial claro de los cambios realizados en el proyecto."**

### 💡 Ventajas de Usar Git
- **🤝 Colaboración en equipo eficiente:** Git permite que múltiples desarrolladores trabajen simultáneamente en el mismo proyecto sin conflictos graves.
- **📜 Historial detallado de cambios:** Cada modificación queda registrada con información sobre quién, cuándo y por qué se realizó.
- **🪄 Trabajo en paralelo mediante ramas:** Los desarrolladores pueden trabajar en nuevas funcionalidades o corregir errores sin afectar la versión principal del código.
- **⚙️ Integración sencilla de nuevas funcionalidades y correcciones:** Git simplifica la integración de cambios en el código.

---

## 🔑 Conceptos Básicos de Git

### ✅ ¿Qué es Git?
Git es un sistema de control de versiones distribuido diseñado para rastrear cambios en archivos, coordinar el trabajo entre varios desarrolladores y administrar el desarrollo de software de forma eficiente.

- **🔗 Distribuido:** Todos los desarrolladores tienen una copia completa del historial del proyecto.
- **⚡️ Velocidad y flexibilidad:** Git está optimizado para ser rápido, incluso en proyectos grandes.
- **🌍 Popularidad:** Es la herramienta de control de versiones más utilizada en el mundo, con soporte para integración con plataformas como GitHub, GitLab y Bitbucket.

### ✅ Repositorios
Un repositorio (o repo) es el lugar donde se almacena todo el código fuente de un proyecto junto con su historial de cambios.

- **📁 Repositorio Local:** Se encuentra en el equipo del desarrollador y es donde se hacen los cambios inicialmente.
- **☁️ Repositorio Remoto:** Se encuentra en una plataforma como GitHub o GitLab, permitiendo la colaboración entre los miembros del equipo.

### ✅ Commits
Un commit es una captura de los cambios realizados en el proyecto. Es un punto de referencia que almacena:
- 🔍 Los cambios realizados.
- ✍️ Un mensaje descriptivo sobre qué se modificó y por qué.
- 👤 Información del autor y la fecha.

---

## 📂 Estructura del Repositorio

### 🗂 Directorios Principales

#### **Servidor `calificaciones`** 📝
- **Raíz:**
  - ⚙️ `.dockerignore`, `.gitignore`, `.travis.yml`, `Dockerfile`: Configuración de Docker, Git y CI/CD.
  - 📄 `calificaciones.yaml`: Archivo de especificación OpenAPI.
  - 📦 `requirements.txt`, `setup.py`: Gestión de dependencias.
  - 📘 `README.md`: Documentación del proyecto.
- **Directorios Importantes:**
  - `openapi_server`:
    - **📜 `controllers`**: Contiene `default_controller.py` y `security_controller.py`, que implementan la lógica principal del servidor y las rutas API.
    - **🗂 `models`**: Incluye modelos ORM como `calificacion.py`, que representan las entidades de la base de datos.
    - **Otros archivos:**
      - 🛠 `CRUD_calificaciones.py`, `databaseCalificaciones.py`, `database_logica.py` manejan operaciones de base de datos y CRUD.

#### **Servidor `contenidos`** 🎬
- **Raíz:**
  - Archivos similares a `calificaciones` como `.gitignore`, `Dockerfile` y `contenidos.yaml`.
  - Configuración CI/CD y manejo de dependencias (`requirements.txt`, `tox.ini`, etc.).
- **Directorios Importantes:**
  - `openapi_server`:
    - **📜 `controllers`**: `default_controller.py` y `security_controller.py` manejan rutas relacionadas con contenidos (por ejemplo, catálogo, reproducción).
    - **🗂 `models`**: Contiene `contenido.py` y otros modelos que mapean las tablas de contenidos en la base de datos.
    - **Otros archivos:**
      - 🛠 `CRUD_contenidos.py`, `databaseContenido.py` gestionan las operaciones de base de datos y CRUD.

#### **Servidor `usuarios`** 👥
- **Raíz:**
  - Estructura similar a los anteriores (`.gitignore`, `Dockerfile`, `usuarios.yaml`).
  - Archivos esenciales como `requirements.txt` y `README.md`.
- **Directorios Importantes:**
  - `openapi_server`:
    - **📜 `controllers`**: `default_controller.py` es el núcleo de la lógica del servidor, y `security_controller.py` gestiona la autenticación.
    - **🗂 `models`**: Modelos como `usuario.py`, `perfil_usuario.py`, `metodo_pago.py`, y `Favoritos.py` mapean diferentes tablas en la base de datos.
    - **Otros archivos:**
      - 🛠 CRUD específicos para `usuarios`, `perfiles`, `métodos de pago` y `favoritos`.
      - 🗄 Scripts de base de datos (`database.py`).

#### **Frontend** 🖥
- **Estructura:**
  - 🗂 `public`: Archivos estáticos como imágenes y manifest.json.
  - 🗂 `src`:
    - **⚙️ Componentes reutilizables**: Carpeta `components`.
    - **📄 Páginas**: Carpeta `pages`, con componentes como `HomePage`, `ContenidoPage`, y `PerfilesPage`.
    - **🛠 Servicios**: Carpeta `services`, contiene archivos como `api.js`.

---

### 🛠 Archivos Esenciales (.gitignore, README.md, etc.)
- **`.gitignore`**:
  - Ignora archivos generados automáticamente:
    - `*.pyc`, `__pycache__`.
    - Archivos de configuración locales como `.env`.
- **`README.md`**:
  - Proporciona una descripción del propósito y las instrucciones para usar cada servidor.
  - Incluye:
    - Pasos de instalación.
    - Uso de la API.
    - Dependencias clave.
- **`requirements.txt`**:
  - Lista dependencias como `Flask`, `SQLAlchemy`, `connexion`, asegurando la reproducibilidad.
- **`Dockerfile`**:
  - Configura el entorno para cada servidor usando contenedores Docker.
  - Basado en imágenes `python:3.x`.
- **CI/CD (`.travis.yml`)**:
  - Define el pipeline de pruebas y despliegue automático.

---

## 🎯 Propósito de Cada Repositorio

### **Servidor `usuarios`** 👤
Gestiona todo lo relacionado con los usuarios:
- 📋 Registro y autenticación.
- 👥 Perfiles (para multicuentas).
- 💳 Métodos de pago.
- ⭐ Funcionalidad de favoritos.

### **Servidor `contenidos`** 🎥
Maneja el catálogo de contenidos (películas, series, etc.):
- 🔄 CRUD de contenidos.
- 🎛 Recuperación de catálogos filtrados por género y orden.
- ▶️ Reproducción de contenidos.

### **Servidor `calificaciones`** ⭐
Se encarga de las valoraciones de los contenidos:
- 🔄 CRUD de calificaciones.
- 📝 Obtener las calificaciones de un contenido específico.
- 🗨 Manejo de comentarios y puntuaciones.

### **Frontend** 🌐
La interfaz de usuario:
- 👨‍💻 Permite a los usuarios interactuar con los servidores.
- ⚛️ Implementado con React.
- 📡 Se comunica con los servidores mediante los endpoints definidos en OpenAPI.

---

## 4. [Flujo de Trabajo en Git](#flujo-de-trabajo-en-git)
   # 🌟 Ramas Usadas en el Proyecto

### 1. **`main`** 🏁
- **Descripción:** 
  - Es la **rama principal** del repositorio.
  - Contiene la **versión final y estable** del código, lista para ser lanzada a producción.
- **Objetivo:** 
  - Todo el código en esta rama debe estar completamente probado y validado.
  - Representa el estado del proyecto en producción.
- **Cuándo fusionar cambios en `main`:**
  - Solo se actualiza cuando una nueva versión del proyecto está lista para su despliegue.

---

### 2. **`develop`** 🚀
- **Descripción:** 
  - Es la **rama de desarrollo**.
  - Actúa como un puente entre las ramas de funcionalidad (`feature`) y la rama principal (`main`).
- **Objetivo:** 
  - Aquí se integran todas las nuevas funcionalidades y correcciones de errores después de haber sido probadas.
- **Cuándo fusionar cambios en `develop`:**
  - Cada vez que una rama `feature` finaliza su desarrollo y pasa las revisiones.

---

### 3. **`feature`** ✨
- **Descripción:** 
  - Son ramas que se utilizan para implementar nuevas funcionalidades o realizar cambios específicos.
  - Estas ramas parten de `develop` y, al finalizar el trabajo, se fusionan de nuevo en `develop`.
- **Objetivo:** 
  - Permitir a los desarrolladores trabajar en paralelo sin afectar la rama de desarrollo estable.
- **Convención de nombres:**
  - `feature/nombre-de-la-funcionalidad`, por ejemplo: `feature/login`, `feature/registro`.
- **Cuándo eliminar una rama `feature`:**
  - Después de que los cambios hayan sido revisados, aprobados y fusionados en `develop`.

---

### 🛠️ **Flujo General de Trabajo**
1. Se crea una nueva rama `feature/nombre-funcionalidad` desde `develop`.
2. Se desarrolla y se realiza el trabajo necesario en la rama `feature`.
3. Una vez completado, se realizan pruebas en la rama `feature`.
4. Se fusiona la rama `feature` en `develop` mediante un Pull Request (PR).
5. Cuando se decide realizar un despliegue, se fusiona `develop` en `main`.

---

### Ejemplo de Flujo
```plaintext
main -----------------------*----------> (Producción)
                            ^
                            |
                          (merge)
                          develop ------*---*---*---->
                             |          ^
                             |          |
                             |     (merge PR)
                             |         
                     feature/login ----->

5. [Comandos de Git Esenciales](#comandos-de-git-esenciales)
   - Inicialización del Repositorio
   - Clonación
   - Añadir Cambios
   - Confirmar Cambios (Commits)
   - Enviar y Obtener Cambios (Push y Pull)
   - Resolución de Conflictos
6. [Ramas del Proyecto](#ramas-del-proyecto)
   - Principales Ramas Utilizadas
   - Proceso para Crear y Fusionar Ramas
   - Ejemplo de Ciclo de Vida de una Rama
7. [Gestión de Conflictos](#gestión-de-conflictos)
   - Tipos de Conflictos Comunes
   - Herramientas para Resolver Conflictos
   - Estrategias de Prevención
8. [Integración Continua y Automatización](#integración-continua-y-automatización)
   - Configuración del CI/CD
   - Integración con Herramientas de Automatización
   - Validaciones de Commits y Pruebas Automáticas
9. [Normas y Buenas Prácticas](#normas-y-buenas-prácticas)
   - Mensajes de Commit Estandarizados
   - Revisión y Aprobación de Pull Requests
   - Política de Merge
   - Uso de Etiquetas (Tags) para Versionado
10. [Configuración del Repositorio Remoto](#configuración-del-repositorio-remoto)
    - Plataforma Utilizada (GitHub, GitLab, etc.)
    - Permisos y Roles
    - Webhooks y Notificaciones
11. [Historial de Cambios](#historial-de-cambios)
    - Revisión del Historial de Commits
    - Búsqueda de Cambios Específicos
    - Análisis de Logs
12. [Gestión de Releases](#gestión-de-releases)
    - Creación de Versiones
    - Estrategia de Deploy
    - Generación de Changelogs
13. [Ejemplos Prácticos](#ejemplos-prácticos)
    - Ciclo Completo de Desarrollo con Git
    - Resolución de Conflictos con Ejemplos
    - Caso de Uso Real
14. [Preguntas Frecuentes (FAQ)](#preguntas-frecuentes-faq)
    - Problemas Comunes y Soluciones
    - Buenas Prácticas de Colaboración
15. [Recursos Adicionales](#recursos-adicionales)
    - Documentación Oficial de Git
    - Herramientas Recomendadas (GitKraken, SourceTree, etc.)
    - Tutoriales y Cursos en Línea

---

## Introducción
Describe el propósito del proyecto y por qué se eligió Git como herramienta de control de versiones. Explica el alcance de la documentación.

## Conceptos Básicos de Git
Profundiza en qué es Git, su importancia y los términos fundamentales.

## Estructura del Repositorio
Presenta un árbol del directorio del repositorio y una breve descripción de cada componente.

```bash
├── src/               # Código fuente del proyecto
├── tests/             # Pruebas unitarias y de integración
├── docs/              # Documentación del proyecto
├── .gitignore         # Archivos ignorados por Git
├── README.md          # Introducción y descripción general
