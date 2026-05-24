
## 🚀 Sprint 1: Definición, Requerimientos y Modelo de Negocio

### 1. Sprint Planning (Inicio del Sprint 1)

* 
**Objetivo del Sprint (Sprint Goal):** Establecer las bases documentales, los roles y el alcance de las historias de usuario de *AlLado*.


* **Backlog del Sprint y Responsables:**
* 
**Chiara Madera:** Redacción del documento con Nombre, descripción corta y descripción larga del proyecto.


* 
**Julio Lasa:** Elaboración del documento con los perfiles de usuarios y roles del sistema.


* 
**William Gonzales:** Confección de la lista de requerimientos funcionales y observaciones.


* 
**Silvio Riveros:** Redacción en formato texto de las historias de usuario numeradas.


* 
**Todo el equipo:** Co-creación y debate del documento del modelo de negocios.





### 2. Daily Scrum (Ejemplo de sesión interdiaria)

* 
**Chiara Madera:** "Ayer terminé las descripciones del proyecto. Hoy apoyaré a William con la revisión de los requerimientos funcionales. No tengo bloqueos."


* 
**Julio Lasa:** "Ayer finalicé los perfiles de usuario. Hoy empezaré a estructurar nuestra propuesta de valor para el modelo de negocios. Sin bloqueos."


* 
**William Gonzales:** "Ayer avancé con la lista de requerimientos funcionales. Hoy los cierro con la ayuda de Chiara. Sin bloqueos."


* 
**Silvio Riveros:** "Ayer redacté las primeras 5 historias de usuario en formato texto. Hoy completaré la numeración de las restantes. Sin bloqueos."



### 3. Sprint Review (Fin del Sprint 1)

* 
**Revisión de Materiales:** El equipo completo expone el compendio de los 5 documentos analíticos fundamentales ante los tutores para validar el negocio y el alcance antes de la entrega.



### 4. Sprint Retrospective (Cierre del Sprint 1)

* **Qué funcionó bien:** La asignación individual permitió avanzar en paralelo de manera muy eficiente.
* 
**Qué se puede mejorar:** Redactar las historias de usuario en formato puro de texto requirió un esfuerzo extra de unificación sintáctica.


* **Plan de Acción:** Acordar una estructura gramatical base para futuros entregables de texto descriptivo.

---

## 🚀 Sprint 2: Diseño de Arquitectura, Interfaces y API Rest

### 1. Sprint Planning (Inicio del Sprint 2)

* 
**Objetivo del Sprint (Sprint Goal):** Modelar la estructura visual, el comportamiento del sistema y el diseño de la API para *AlLado*.


* **Backlog del Sprint y Responsables:**
* 
**Chiara Madera:** Diseño de los bocetos de la Interfaz de Usuario (archivo `.penpot` y capturas `.png`).


* 
**Julio Lasa:** Modelado de los Diagramas de Casos de Uso en formato `.puml`.


* 
**William Gonzales:** Modelado de los Diagramas de Clases / Paquetes en `.puml`.


* 
**Silvio Riveros:** Modelado de los Diagramas de Actividad / Secuencia en `.puml`.


* 
**Julio Lasa y William Gonzales:** Diseño de la API Rest (listados de URLs con DTOs en `.md`).





### 2. Daily Scrum (Ejemplo de sesión interdiaria)

* 
**Chiara Madera:** "Ayer exporté las capturas .png de Penpot. Hoy terminaré de pulir el archivo ejecutable .penpot para pasárselo al equipo. Sin bloqueos."


* 
**Julio Lasa:** "Ayer subí el código .puml de los casos de uso. Hoy trabajaré con William en definir el listado de URLs de la API Rest. Sin bloqueos."


* 
**William Gonzales:** "Ayer estuve estructurando el diagrama de clases. Hoy definiré los DTOs en el archivo .md junto a Julio. Sin bloqueos."


* 
**Silvio Riveros:** "Ayer avancé con el diagrama de actividad. Hoy haré el de secuencia en .puml basándome en el diseño de API que terminen los chicos. Sin bloqueos."



### 3. Sprint Review (Fin del Sprint 2)

* 
**Revisión de Materiales:** Presentación de los diagramas técnicos `.puml`, la documentación de la API en `.md` y los prototipos visuales exportados para validar la consistencia de la arquitectura con los profesores.



### 4. Sprint Retrospective (Cierre del Sprint 2)

* 
**Qué funcionó bien:** Centralizar el modelado en PlantUML (`.puml`) agilizó drásticamente el control de versiones en Git.


* 
**Qué se puede mejorar:** El mapeo de DTOs se demoró un poco por cambios de último momento en el diagrama de clases.


* 
**Plan de Acción:** Congelar el modelo de datos básico unas horas antes de empezar a redactar las especificaciones de la API.



---

## 🚀 Sprint 3: Programación en Capas, Integración y Control de Commits

### 1. Sprint Planning (Inicio del Sprint 3)

* 
**Objetivo del Sprint (Sprint Goal):** Desarrollar la arquitectura de software de forma secuencial, garantizando la participación y autoría de código por parte de todos los miembros del equipo en el repositorio.


* **Backlog del Sprint y Responsables:**
* 
**Fase Inicial:** **Chiara, Julio, William y Silvio** programarán en conjunto las clases `Entity` y los componentes `Repository` de sus respectivos módulos asignados.


* 
**Fase Intermedia:** Todo el equipo avanzará en la implementación de la capa lógica con los componentes `Service`.


* 
**Fase Final:** Todo el equipo desarrollará los puntos de entrada expuestos en los `Controllers`.


* 
**Regla Estricta del Sprint:** Cada integrante es responsable absoluto de subir sus propios avances, asegurando que **todos** dejen una traza clara de commits en el repositorio común.





### 2. Daily Scrum (Ejemplo de sesión interdiaria)

* 
**Chiara Madera:** "Ayer finalicé mis clases Entity. Hoy arranco a codificar los Repository asociados a mi módulo y haré el push correspondiente. Sin bloqueos."


* 
**Julio Lasa:** "Ayer completé la persistencia de datos (Entity/Repository) de mi sector. Hoy comienzo directamente a escribir la lógica de negocio en la capa Service. Ya dejé mis commits en la rama. Sin bloqueos."


* 
**William Gonzales:** "Ayer estuve trabajando en los Service de usuarios. Hoy planeo terminarlos y empezar a armar los primeros Controllers para exponer las rutas. Subiré los commits por la tarde. Sin bloqueos."


* 
**Silvio Riveros:** "Ayer dejé listos mis Services asignados. Hoy me enfocaré al 100% en el desarrollo de los Controllers correspondientes. Bloqueo: Esperando que William suba un cambio específico para poder testear mi endpoint."



### 3. Sprint Review (Fin del Sprint 3)

* 
**Revisión de Materiales:** Demostración técnica del backend siguiendo el flujo por capas: `Controller` $\rightarrow$ `Service` $\rightarrow$ `Repository` $\rightarrow$ `Entity`. Adicionalmente, el equipo realiza una auditoría visual del historial de Git frente a los docentes para constatar y validar los commits individuales de cada integrante.



### 4. Sprint Retrospective (Cierre del Sprint 3 / Entrega Final)

* 
**Qué funcionó bien:** Seguir estrictamente el orden de desarrollo secuencial por capas evitó conflictos severos de integración y dependencias circulares en el código.


* 
**Qué se puede mejorar:** Al principio costó fragmentar las tareas lo suficiente para que todos hicieran commits constantes desde el primer día.


* 
**Plan de Acción (Para futuros proyectos):** Implementar la política de que ninguna funcionalidad se considere terminada si no viene acompañada de pequeños commits diarios debidamente identificados.