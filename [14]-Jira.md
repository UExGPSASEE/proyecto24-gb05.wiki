
<h1>🚀 Gestión del Progreso del Proyecto Web: Metodología UP y Uso de Jira 🛠️</h1>

<p>📈 La gestión del progreso del proceso de desarrollo es una etapa fundamental en cualquier proyecto de ingeniería del software. En el contexto de nuestro proyecto, se han asignado cuidadosamente los diversos casos de uso entre los miembros del equipo. Este enfoque no solo permite la distribución equitativa de la carga de trabajo, sino que también fomenta un ambiente colaborativo y de responsabilidad compartida 🤝.</p>

<p>Para facilitar este proceso de gestión, hemos optado por implementar la herramienta Jira 📋. Jira, una popular herramienta de gestión de proyectos, despliega una variedad de funcionalidades que simplifican la coordinación y el seguimiento de tareas. Su interfaz intuitiva y sus capacidades de personalización lo convierten en un recurso invaluable para nuestro equipo, facilitando la visualización clara del progreso y la identificación de posibles obstáculos.</p>

<h2>1. Metodología Unified Process (UP) Adaptada a Jira</h2>

<p>Aunque el marco de trabajo del <strong>Unified Process (UP)</strong> es el que hemos elegido para estructurar nuestro desarrollo, debido a las limitaciones de Jira con respecto a esta metodología, hemos optado por adaptar algunos conceptos al sistema de <strong>Scrum</strong> 🏃, usando Sprints en lugar de Iteraciones. Cada Sprint representa una iteración dentro del modelo UP y tiene una duración de una semana.</p>

<p>En Jira, hemos hecho las siguientes adaptaciones:</p>
<ul>
    <li><strong>Caso de Uso:</strong> En Jira, se han representado como "Tareas Épicas" o "Epics" 📊. Cada caso de uso está compuesto por múltiples tareas relacionadas con las disciplinas del ciclo de vida del software.</li>
    <li><strong>Disciplina:</strong> Las disciplinas del modelo UP (Análisis, Diseño, Implementación, etc.) se han convertido en "Historias de Usuario" dentro de Jira, que se subdividen en subtareas 📝.</li>
    <li><strong>Iteración:</strong> Las iteraciones UP se han definido como "Sprints" 🕒. Cada Sprint se corresponde con una semana de trabajo.</li>
</ul>

<h2>2. Rotación de Roles dentro del Equipo 🔄</h2>

<p>Para fomentar la participación activa y el desarrollo de habilidades en todos los miembros del equipo, hemos implementado un sistema de rotación de roles a lo largo de las iteraciones . Cada miembro del equipo asume diferentes roles de gestión y desarrollo en cada Sprint.</p>

<p>Los miembros del equipo son los siguientes:</p>
<ul>
    <li>Ángel Urbina Bello - Señor Blanco ⚪</li>
    <li>Jorge Valle Neila - Señor Marrón 🟤</li>
    <li>Martín Iglesias López - Señor Naranja 🟧</li>
    <li>Javier Arias Rodríguez - Señor Azul 🔵</li>
</ul>

<p>En cada Sprint, los roles de <strong>Project Manager</strong>, <strong>Arquitecto de Software</strong>, <strong>Desarrollador Senior</strong>, y <strong>Desarrollador Junior</strong> cambian de la siguiente manera:</p>

<table>
    <thead>
        <tr>
            <th>📅 Semana</th>
            <th>🧑‍💼 Project Manager</th>
            <th>🖥️ Arquitecto Software</th>
            <th>👨‍💻 Desarrollador Senior</th>
            <th>👨‍💻 Desarrollador Junior</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>SrBlanco</td>
            <td>SrMarrón</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
        </tr>
        <tr>
            <td>2</td>
            <td>SrMarrón</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
            <td>SrBlanco</td>
        </tr>
        <tr>
            <td>3</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
            <td>SrBlanco</td>
            <td>SrMarrón</td>
        </tr>
        <tr>
            <td>4</td>
            <td>SrAzul</td>
            <td>SrBlanco</td>
            <td>SrMarrón</td>
            <td>SrNaranja</td>
        </tr>
        <tr>
            <td>5</td>
            <td>SrBlanco</td>
            <td>SrNaranja</td>
            <td>SrMarrón</td>
            <td>SrAzul</td>
        </tr>
        <tr>
            <td>6</td>
            <td>SrMarrón</td>
            <td>SrBlanco</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
        </tr>
        <tr>
            <td>7</td>
            <td>SrAzul</td>
            <td>SrMarrón</td>
            <td>SrBlanco</td>
            <td>SrNaranja</td>
        </tr>
    </tbody>
</table>

<h2>3. Uso de Jira para la Planificación y Seguimiento 📊</h2>

<p>Dentro de Jira, hemos dividido los casos de uso en tareas épicas, las cuales a su vez contienen tareas más pequeñas que pertenecen a las distintas disciplinas. Estas tareas están vinculadas entre sí utilizando la funcionalidad de dependencias de Jira, asegurando que el trabajo siga un flujo lógico. Algunas tareas no pueden comenzar hasta que se completen otras, lo cual hemos gestionado utilizando la etiqueta <strong>"blocked by" ⛔</strong>.</p>

<h3>Dependencias Principales 🔗</h3>

<table>
    <thead>
        <tr>
            <th>🔒 Tarea Bloqueada</th>
            <th>🔓 Bloqueada por</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Definir arquitectura técnica 🏗️</td>
            <td>Recolección de requisitos 📑</td>
        </tr>
        <tr>
            <td>Implementar módulo de autenticación 🔑</td>
            <td>Definir arquitectura técnica 🏗️</td>
        </tr>
        <tr>
            <td>Realizar pruebas unitarias del módulo A 🧪</td>
            <td>Implementar módulo de autenticación 🔑</td>
        </tr>
        <tr>
            <td>Desplegar en el entorno de pruebas 🛠️</td>
            <td>Completar pruebas unitarias 🧪</td>
        </tr>
    </tbody>
</table>

<h2>4. Etiquetado de Tareas en Jira 🏷️</h2>

<p>El uso de etiquetas en Jira ha sido crucial para organizar y priorizar las tareas. Las etiquetas permiten identificar rápidamente el caso de uso al que pertenece una tarea, el rol que la está ejecutando, y la disciplina a la que corresponde. A continuación se detallan los tipos de etiquetas que hemos utilizado:</p>

<ul>
    <li><strong>CUXX:</strong> Indica el Caso de Uso al que pertenece la tarea, donde "XX" es el número del caso de uso 📊.</li>
    <li><strong>ITX</strong> Etiquetas que indican en que iteración se está realizando la tarea💻.</li>
</ul>

<h2>5. Asignación de Casos de Uso por Iteración 🗂️</h2>

<p>La siguiente tabla muestra cómo hemos distribuido los casos de uso entre los diferentes miembros del equipo, asegurando que cada uno tenga una carga de trabajo balanceada ⚖️ y que participen en la implementación de distintas funcionalidades críticas.</p>

<table>
    <thead>
        <tr>
            <th>📅 Iteración</th>
            <th>🧑‍💼 PM</th>
            <th>🖥️ AS</th>
            <th>👨‍💻 DS</th>
            <th>👨‍💻 DJ</th>
            <th>🎯 Casos de Uso Asignados</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>SrBlanco</td>
            <td>SrMarrón</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
            <td>CU1, CU5, CU8, CU9, CU16</td>
        </tr>
        <tr>
            <td>2</td>
            <td>SrMarrón</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
            <td>SrBlanco</td>
            <td>CU1, CU5, CU8, CU9, CU16, CU20, CU10</td>
        </tr>
        <tr>
            <td>3</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
            <td>SrBlanco</td>
            <td>SrMarrón</td>
            <td>CU1, CU5, CU8, CU9, CU16, CU20, CU10, CU6, CU7, CU2</td>
        </tr>
        <tr>
            <td>4</td>
            <td>SrAzul</td>
            <td>SrBlanco</td>
            <td>SrMarrón</td>
            <td>SrNaranja</td>
            <td>CU20, CU10, CU6, CU7, CU2, CU12, CU11, CU17</td>
        </tr>
        <tr>
            <td>5</td>
            <td>SrBlanco</td>
            <td>SrNaranja</td>
            <td>SrMarrón</td>
            <td>SrAzul</td>
            <td>CU6, CU7, CU2, CU12, CU11, CU17, CU3, CU13, CU15</td>
        </tr>
        <tr>
            <td>6</td>
            <td>SrMarron</td>
            <td>SrBlanco</td>
            <td>SrNaranja</td>
            <td>SrAzul</td>
            <td>CU20, CU10, CU6, CU7, CU2, CU12, CU11, CU17, CU3, CU13, CU15</td>
        </tr>
        <tr>
            <td>7</td>
            <td>SrAzul</td>
            <td>SrMarron</td>
            <td>SrBlanco</td>
            <td>SrNaranja</td>
            <td>CU1, CU5, CU8, CU9, CU16, CU12, CU11, CU17, CU3, CU13, CU15</td>
        </tr>
    </tbody>
</table>

<h2>6️⃣ Conclusión 🎯</h2>

<p>La implementación de este proyecto bajo las directrices del <strong>Unified Process (UP)</strong>, ajustadas al uso de <strong>Scrum</strong> en Jira, ha sido un proceso intensivo y colaborativo que nos ha permitido estructurar detalladamente las fases del desarrollo antes de su ejecución 💡. La rotación de roles durante la planificación ha sido fundamental para equilibrar la carga de tareas entre los miembros del equipo, garantizando una asignación asequible para todos y permitiendo que cada uno de nosotros se involucre en las diversas áreas del proyecto. Aunque aún no hemos llevado a cabo las iteraciones, esta planificación nos ha brindado una visión integral de las responsabilidades que cada uno asumirá en las próximas fases.</p> <p>El uso de <strong>Jira</strong> en esta etapa de planificación ha sido una herramienta muy valiosa, que nos ha permitido abordar el proyecto con un enfoque profesional más cercano al entorno laboral real. En comparación con herramientas como Project Libre, que resulta más limitada, Jira nos ha ofrecido funcionalidades avanzadas de organización y visualización de tareas, con opciones como el etiquetado, el manejo de dependencias y la gestión de roles de forma rotativa 🌍. Esta experiencia en Jira no solo ha estructurado el flujo de trabajo de una manera clara y eficiente, sino que también ha facilitado un seguimiento detallado de cada actividad y nos ha permitido anticipar los obstáculos y requerimientos específicos de cada fase.</p> <p>La colaboración entre los miembros del equipo, reforzada por la rotación de roles 🔄, ha fomentado un ambiente de aprendizaje y participación activa, asegurando que cada uno de nosotros pueda contribuir en diferentes áreas del proyecto. El éxito de este enfoque se refleja en la capacidad del equipo para adaptarse rápidamente a los cambios y mantener el ritmo de trabajo necesario para cumplir con los objetivos planteados en esta fase de planificación 🏆.</p> <p>Para todos los miembros del equipo, esta ha sido la primera ocasión de involucrarnos en una planificación exhaustiva de un proyecto, y el proceso nos ha permitido aprender y comprender las ventajas que Jira aporta en la gestión de proyectos complejos. La plataforma nos ha enseñado a estructurar tareas, balancear cargas de trabajo y realizar un seguimiento sistemático de todas las fases del desarrollo, elementos clave que serán de gran utilidad en futuras iniciativas tanto académicas como profesionales 🔄📅. La capacidad del equipo para adaptarse y colaborar eficazmente en esta etapa inicial ha sido clave para mantener una organización sólida y cumplir con los objetivos planteados en cada fase de la planificación 📋.</p>
