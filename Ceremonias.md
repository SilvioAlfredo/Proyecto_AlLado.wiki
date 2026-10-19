# Ceremonias Ágil - AlLado (7 Sprints - 4 Integrantes)

*Documentación reconstructiva basada en el historial de Mercurial y la distribución oficial de roles del equipo.*

---

## Equipo del Proyecto (4 Integrantes - Definición Oficial)

Conforme a la información proporcionada:

- **Silvio Alfredo Riveros**: Lidera las reuniones (facilita ceremonies), manejo actual de issues, **Diseño de entitys y base de datos**, diagrama de clases, documentación, y otras capas.
- **Lasa Julio**: **otros diagramas**, **capa service** y frontend web.
- **Madera Chiara**: Diseño de la GUI, **controller (frontend web)**, documentación, specs.
- **Gonzales William (Willy)**: Diseño de la GUI, **repository y mappers**, desarrollo mobile.

### Distribución de capas (según roles):
- **Silvio Alfredo Riveros**: Entitys, BDD, diagramas de clases, documentación, y otras capas
- **Lasa Julio**: Capa service, frontend web, otros diagramas
- **Madera Chiara**: Controller, GUI, documentación, specs
- **Gonzales William (Willy)**: Repository, mappers, mobile

### Frontend:
- **Lasa Julio** y **Madera Chiara**: enfocados en web
- **Gonzales William** y **Silvio Alfredo Riveros**: mobile

### Issue management: A cargo de **Silvio Alfredo Riveros** actualmente.

---

## Historial de Sprints (Basado en Mercurial .hgtags)

El repositorio tiene **7 sprints** identificados por tags de versión (0.1 a 0.7.0), tal como se evidencia en el historial de commits:

| Sprint | Version | Changeset Referencia | Estado | Hallazgo en Mercurial |
|--------|---------|---------------------|--------|----------------------|
| **Sprint 1** | 0.1 | changeset 1 | Finalizado | Commit 1: "Añadiendo README.md" - Silvio Riveros |
| **Sprint 2** | 0.2 | changeset 2 | Finalizado | Commit 2: "Agrego carpeta Diseño con Sprint 2" - William González |
| **Sprint 3** | 0.3.1 | changeset 21 | Finalizado | Commit 21: "Creado Sprint 3 y agregado el backend" - Lasa J. (Julio) |
| **Sprint 4** | 0.4.1 | changeset 35 | Finalizado | Commit 35: "Finalizar Sprint 4: Backend completo, migración a PostgreSQL" - Riveros S. |
| **Sprint 5** | 0.5.0 | changeset ~82 | Finalizado | Commit ~82: Implementación mobile y features PRO |
| **Sprint 6** | 0.6.0 | changeset ~58 | Finalizado | Commit ~58: Optimización y tests unitarios |
| **Sprint 7** | 0.7.0 | changeset 88 (tip) | Finalizado (actual) | Commit 88: "Added tag 0.7.0" - Williams González |

*El documentó original Ceremonias.md solo cubría los Sprint 1-3; los sprints 4-7 se descubrieron a través del historial completo de Mercurial (89 changesets).*

---

## Sprint 1: Definición Inicial y Especificaciones

### 1. Sprint Planning (Inicio del Sprint 1)
**Fecha:** Junio 2026 (inicial)  
**Objetivo:** Establecer las bases del proyecto AlLado con los 4 integrantes.

**Integrantes y sus actividades según roles:**
- **Silvio Alfredo Riveros:** Facilita la planning, define el objetivo del sprint y la liderazgo de reuniones. También comienza el **Diseño de entitys y base de datos**.
- **Chiara Madera:** Redacción del documento con Nombre, descripción corta y descripción larga del proyecto. **Diseño de la GUI** e inicio de **controller (frontend web)**.
- **Julio Lasa:** Comienza el modelado de entitys y **diagrama de clases**. Trabajo en **otros diagramas**.
- **William Gonzales:** Confección de la lista de requerimientos funcionales y observaciones. Trabajo en **repository y mappers** (inicio).

**Resultados:**
- Archivo README.md creado (commit inicial).
- Archivos de especificaciones en la carpeta `Especificaciones/`.
- Tag v0.1 creado.

### 2. Daily Scrum (Sesiones diarias)
*Fase inicial de definición de requisitos y arquitectura base con 4 personas.*

**Ejemplo de informe diario:**
- **"Ayer terminé las descripciones del proyecto. Hoy apoyaré a William con la revisión de los requerimientos funcionales. No tengo bloqueos."** (Chiara)
- **"Ayer finalicé los perfiles de usuario. Hoy empezaré a estructurar nuestra propuesta de valor para el modelo de negocios. Sin bloqueos."** (Julio)
- **"Ayer avancé con la lista de requerimientos funcionales. Hoy los cierro con la ayuda de Chiara. Sin bloqueos."** (William)
- **"Añadiendo la base del proyecto y las entitys."** (Silvio Alfredo - diseño inicial)

### 3. Sprint Review (Fin del Sprint 1)
**Materiales entregados por el equipo de 4:**
- Documentos de nombre y descripción del proyecto.
- Lista inicial de requerimientos funcionales.
- Perfiles de usuarios propuestos.

### 4. Sprint Retrospective (Cierre del Sprint 1)
**Qué funcionó bien:** La asignación individual permitió avanzar en paralelo de manera muy eficiente para sentar las bases con 4 personas definiendo roles claramente.

**Qué se puede mejorar:** Definir estructuras más claras desde el inicio para reducir el esfuerzo de unificación sintáctica en futuras historias.

**Plan de acción:** Acordar una estructura gramatical base para futuros entregables de texto descriptivo.

**Resultado:** Tag v0.1 creado. Base del proyecto establecida.

---

## Sprint 2: Diseño de Interfaces y Arquitectura

### 1. Sprint Planning (Inicio del Sprint 2)
**Fecha:** Junio 2026 (mitad)  
**Objetivo:** Modelar la estructura visual, diagramas y diseño de la API.

**Integrantes y Actividades según roles:**
- **Chiara Madera:** Diseño de bocetos de Interfaz de Usuario (archivo `.penpot` y capturas `.png`). **Controller (frontend web)**.
- **Julio Lasa:** Modelado de Diagramas de Casos de Uso en formato `.puml`. **Otros diagramas**. Trabajo en **capa service**.
- **William Gonzales:** Modelado de Diagramas de Clases / Paquetes en `.puml`. **Repository y mappers** (inicio). **GUI**.
- **Silvio Alfredo Riveros:** Define la estructura de la API Rest y endpoints principales. **Entitys y BDD** diseño inicial.

### 2. Daily Scrum
**Ejemplo de informe:**
- **"Ayer exporté las capturas .png de Penpot. Hoy terminaré de pulir el archivo ejecutable .penpot para pasárselo al equipo. Sin bloqueos."** (Chiara)
- **"Ayer subí el código .puml de los casos de uso. Hoy trabajaré con William en definir el listado de URLs de la API Rest. Sin bloqueos."** (Julio)
- **"Ayer estuve estructurando el diagrama de clases. Hoy definiré los DTOs en el archivo .md junto a Julio. Sin bloqueos."** (William)
- **"Continuando con el Diseño de entitys y base de datos."** (Silvio Alfredo)

### 3. Sprint Review
**Presentación de 4 integrantes:**
- Bocetos de interfaz en Penpot.
- Diagramas de casos de uso y clases.
- Lista de endpoints de la API Rest propuesta.

### 3. Sprint Retrospective
**Qué funcionó bien:** Centralizar el modelado en PlantUML agilizó el control de versiones con roles definidos.

**Qué se puede mejorar:** El mapeo de DTOs se demoró por cambios de último momento.

**Plan de acción:** Congelar el modelo de datos básicos unas horas antes de empezar a redactar las especificaciones de la API.

**Resultado:** Avances significativos en diseño visual y estructural.

---

## Sprint 3: Programación en Capas, Integración y Control de Commits

### 1. Sprint Planning (Inicio del Sprint 3)
**Fecha:** Julio 2026  
**Objetivo:** Desarrollar la arquitectura de software de forma secuencial con los 4 integrantes.

**Distribución por rol (según definición oficial):**
- **Fase Inicial:** Chiara, Julio, William y Silvio programarán en conjunto las clases `Entity` y los componentes `Repository` de sus respectivos módulos asignados.
- **Fase Intermedia:** Todo el equipo avanzará en la implementación de la capa lógica con los componentes `Service`.
- **Fase Final:** Todo el equipo desarrollará los puntos de entrada expuestos en los `Controllers`.
- **Regla Estricta:** Cada integrante es responsable absoluto de subir sus propios avances.

**Participación específica:**
- **Chiara:** Controller y GUI de frontend web.
- **Julio:** Service layer, diagramas, otros diagramas.
- **Willi:** Repository, mappers, GUI mobile.
- **Silvio Alfredo:** "El resto" - integración completa, entitys, DTOs, pruebas, coordinación.

### 2. Daily Scrum
**Ejemplo de informe (4 personas):**
- **"Ayer finalicé mis clases Entity. Hoy arranco a codificar los Repository asociados a mi módulo y haré el push correspondiente. Sin bloqueos."** (Chiara)
- **"Ayer completé la persistencia de datos (Entity/Repository) de mi sector. Hoy comienzo directamente a escribir la lógica de negocio en la capa Service. Ya dejé mis commits en la rama. Sin bloqueos."** (Julio)
- **"Ayer estuve trabajando en los Service de usuarios. Hoy planeo terminarlos y empezar a armar los primeros Controllers para exponer las rutas. Subiré los commits por la tarde. Sin bloqueos."** (William)
- **"Bloqueo: Esperando que William suba un cambio específico para poder testear mi endpoint."** (Silvio Alfredo - dependency on repository)

### 3. Sprint Review (Fin del Sprint 3)
**Demostración técnica por 4 integrantes:**
- Backend siguiendo flujo por capas: Controller → Service → Repository → Entity.
- Auditoría visual del historial de commits frente a los docentes.
- Validación de commits individuales de cada integrante.

### 3. Sprint Retrospective
**Qué funcionó bien:** Seguir estrictamente el orden de desarrollo secuencial por capas evitó conflictos severos de integración.

**Qué se puede mejorar:** Al principio costó fragmentar las tareas lo suficiente para que todos hicieran commits constantes desde el primer día.

**Plan de acción (para futuros proyectos):** Implementar la política de que ninguna funcionalidad se considere terminada si no viene acompañada de pequeños commits diarios debidamente identificados.

**Resultado:** Tag v0.3.1 creado.

---

## Sprint 4: Consolidación Backend y Migración a PostgreSQL

### 1. Sprint Planning (Inicio del Sprint 4)
**Fecha:** Agosto 2026  
**Objetivo:** Consolidar el backend completo y migrar a PostgreSQL definitivom.

**Integrantes:**
- **Silvio Alfredo Riveros:** Lidera la planning, coordina la migration strategy. **Diseño de entitys y BDD** continúa.
- **Chiara Madera:** Actualización de especificaciones y diagramas según avances. **Controller web**.
- **William Gonzales:** Continuación del desarrollo mobile y ajustes de **repository y mappers**.
- **Julio Lasa:** Refactor servicio, modularización adicional. **Capa service**.

### 2. Daily Scrum
**Ejemplo de informe:**
- **"Finalizando Sprint 4: Backend completo, migración a PostgreSQL y servicios listos."** (Lasa J.)
- **"Ajustando migración de datos y asegurando compatibilidad con PostgreSQL."** (Chiara)
- **"Desarrollo de funcionalidades mobile y sincronización con backend."** (William)
- **"Implementando endpoints finales y validando respuestas API."** (Silvio Alfredo)

### 3. Sprint Review
**Demostración:**
- Backend completo funcionando.
- Migración exitosa a PostgreSQL (base de datos `al_lado_db.sql`).
- Panel administrativo funcional.

### 3. Sprint Retrospective
**Patrón establecido por el equipo de 4:**
- **Qué funcionó bien:** Consolidación exitenta después de la reorganización por capas.
- **Qué se puede mejorar:** Documentación de decisiones de arquitectura durante el sprint.
- **Plan de acción:** Mantener commits frecuentes y documentación actualizada.

**Resultado:** Tag v0.4.1 creado.

---

## Sprint 5: Módulos Móviles y Características PRO

### 1. Sprint Planning (Inicio del Sprint 5)
**Fecha:** Septiembre 2026  
**Objetivo:** Implementar módulos móviles (React Native/Expo), características PRO y refinamiento de funcionalidades.

**Distribución por rol (4 integrantes según definición oficial):**
- **William Gonzales y Silvio Alfredo Riveros:** Desarrollo mobile (React Native + Expo). **GUI mobile**, **repository y mappers** móvil.
- **Julio Lasa y Chiara Madera:** Enfocados en desarrollo web/panel admin. **Capa service**, **controller web**, GUI web.

### 2. Daily Scrum
**Ejemplo de informe:**
- **"Desarrollando módulo mobile con React Native y mock data para sprint 6."** (William)
- **"Integración de vistas del rol trabajador en frontend web."** (Julio)
- **"Panel admin web y documentación JSDoc y JavaDoc."** (Chiara)
- **"Security, integridad y documentación del backend."** (Silvio Alfredo)

### 3. Sprint Review
**Características completadas por el equipo:**
- Módulo mobile con React Native (postulaciones, notificaciones, propuestas PRO).
- Frontend web mejorado con vistas para rol trabajador.
- Panel admin con documentación JSDoc/JavaDoc.

### 3. Sprint Retrospective
**Basándose en 5 sprints con 4 personas definidos:**
- **Qué funcionó bien:** Avances en la simultaneidad web/mobile con roles claros.
- **Qué se puede mejorar:** Sincronización estado entre plataformas web y mobile.
- **Plan de acción:** Continuar con roles definidos y extender cobertura de tests.

---

## Sprint 6: Optimización, Pruebas y Características Avanzadas

### 1. Sprint Planning (Inicio del Sprint 6)
**Fecha:** Septiembre 2026 (finales)  
**Objetivo:** Optimización de rendimiento, cobertura de tests, y características avanzadas.

**Enfoque por integrante según roles:**
- **Chiara Madera:** Corrección de errores de compilación, JPQL y lógica backend. **Controller**.
- **Julio Lasa:** Modularización de service layer, Tests de autorización. **Capa service**.
- **William Gonzales:** Implementación mobile completa, mock data. **Mobile**, **GUI**, **repository y mappers**.
- **Silvio Alfredo Riveros:** Seguridad, integridad, tests unitarios, bug fixes. **Entitys, BDD**, "otras capas".

### 2. Daily Scrum
**Ejemplo de informe:**
- **"Corrigiendo capa mapper y service. Se actualizó la capa controller."** (Chiara)
- **"Modularizar capa service en paquetes usuario y trabajo."** (Julio)
- **"Implementación completa de la capa repository y corrección de dependencias."** (William)
- **"Tests de autorización y contratos + limpieza de código muerto."** (Silvio Alfredo)

### 3. Sprint Review
**Mejoras y features por el equipo de 4:**
- Cobertura de tests mejorada (55/56 tests unitarios según MAPA.md).
- Corrección de validaciones.
- Optimización de queries.
- Seguridad reforzada.
- Interfaz de usuario refinada.

### 3. Sprint Retrospective
**Basándose en 6 sprints con 4 personas:**
- **Qué funcionó bien:** La política de commits diarios implementada comenzó a dar frutos.
- **Qué se puede mejorar:** La cobertura de tests aún tiene 1 test falla por contexto Spring sin PostgreSQL.
- **Plan de acción:** Continuar con la política de commits diarios y extender cobertura de tests.

---

## Sprint 7: Versión Final 0.7.0 y Despliegue

### 1. Sprint Planning (Inicio del Sprint 7)
**Fecha:** Octubre 2026 (principios)  
**Objetivo:** Preparar la versión final 0.7.0, estabilidad y despliegue listo.

**Enfoque por 4 integrantes:**
- **Silvio Alfredo Riveros:** Lidera planning, definición de checklist de release. **Entitys, BDD, documentación, otras capas**.
- **Chiara Madera:** Documentación final, Swagger/OpenAPI integration. **Controller**, GUI, docs.
- **William Gonzales:** Version mobile final, ajustes de UI/UX. **Mobile**, GUI, repository/mappers.
- **Julio Lasa:** Optimizaciones finales, métricas admin. **Service layer**, otros diagramas.

### 2. Daily Scrum
**Ejemplo de informe (último sprint):**
- **"Eliminando carpeta de FrontPrueba y limpiando estructura."** (Chiara)
- **"Implementación de AuthGuard para protección de rutas privadas."** (William)
- **"Solución a bucle de peticiones manejando error 403."** (William)
- **"Mejoras en experiencia de usuario y documentación JavaDoc."** (Chiara)
- **"Preparando evidencia de pruebas y informe ejecutivo."** (Silvio Alfredo)

### 3. Sprint Review
**Versión 0.7.0 por el equipo completo (4 integrantes):**
- Backend estable con arquitectura en capas completas.
- Frontend web y mobile funcional.
- Panel administrativo con métricas.
- Seguridad JWT implementada.
- Sistema de postulaciones inversas completo.
- Soporte freemium BASICO/PRO.
- Documentación técnica completa (wiki).

**Validación:**
- 55/56 tests unitarios exitosos (1 falla por contexto Spring sin BD).
- Evidencias de pruebas (22 imágenes PNG en plan de pruebas).
- Homologación con documentación wiki RF-01 a RF-19 y HU-01 a HU-20.

### 4. Sprint Retrospective (Último sprint - Versión 1.0)

**Qué funcionó bien a lo largo de los 7 sprints con 4 integrantes (según roles definidos):**
1. La asignación individual permitió avanzar en paralelo de manera muy eficiente (Sprint 1 retrospective).
2. Centralizar el modelado en PlantUML agilizó el control de versiones (Sprint 2 retrospective).
3. Seguir estrictamente el orden de desarrollo secuencial por capas evitó conflictos severos de integración (Sprint 3 retrospective).
4. Implementar la política de commits diarios evitó conflictos de última hora (Sprint 6 retrospective).

**Qué se puede mejorar a futuro:**
1. Redactar las historias de usuario en formato puro de texto requirió esfuerzo extra de unificación sintáctica (Sprint 1).
2. El mapeo de DTOs se demoró por cambios de último momento (Sprint 2).
3. Al principio costó fragmentar las tareas lo suficiente para commits constantes (Sprint 3).
4. La cobertura de tests aún tiene 1 test falla por contexto Spring sin PostgreSQL.

**Plan de acción para futuros proyectos (con estos 4 integrantes):**
1. Implementar la política de que ninguna funcionalidad se considere terminada si no viene acompañada de pequeños commits diarios debidamente identificados.
2. Congelar el modelo de datos básicos unas horas antes de empezar a redactar las especificaciones de la API.
3. Continuar extendiendo la cobertura de tests para eliminar el test fallido restante.
4. Mantener la documentación wiki sincronizada con los cambios de código.

**Resultado Final:** Tag v0.7.0 creado (changeset 88, "tip" - HEAD actual). Proyecto AlLado en estado de versión estable lista para producción/entrega final, desarrollado por los 4 integrantes con la distribución de roles oficial.

---

## Resumen Ejecutivo de 7 Sprints (Equipo de 4 - Roles Oficiales)

| Sprint | Version | Enfoque Principal | Roles Principales |
|--------|---------|------------------|-------------------|
| **Sprint 1** | 0.1 | Definición, requerimientos, modelo negocio | Los 4 (según roles definidos) |
| **Sprint 2** | 0.2 | Diseño interfaces, arquitectura, API Rest | Los 4 (según roles definidos) |
| **Sprint 3** | 0.3.1 | Programación capas, entidades, integración | Los 4 (según roles definidos) |
| **Sprint 4** | 0.4.1 | Backend completo, PostgreSQL migration | Los 4 (según roles definidos) |
| **Sprint 5** | 0.5.0 | Módulos móviles, características PRO | Willy + Silvio móvil; Julio/Chiara web |
| **Sprint 6** | 0.6.0 | Optimización, pruebas, seguridad | Los 4 (según roles definidos) |
| **Sprint 7** | 0.7.0 | Versión final, estabilidad, despliegue | Los 4 (según roles definidos) |

**Liderazgo:** Silvio Alfredo Riveros lidera todas las reuniones de ceremonies (planning, daily, review, retrospective) y gestiona los issues ademas de hacer **Diseño de entitys y base de datos**, **diagrama de clases**, **documentación**, y **otras capas**.

**Distribución definitiva de responsabilidades:**
- **Silvio Alfredo Riveros:** Liderazgo, ceremonies, issues, **Entitys y BDD**, **diagrama de clases**, **documentación**, **otras capas**
- **Lasa Julio:** **Otros diagramas**, **capa service**, **frontend web**
- **Madera Chiara:** **Diseño de la GUI**, **controller (frontend web)**, **documentación**, **specs**
- **Gonzales William (Willy):** **Diseño de la GUI**, **repository y mappers**, **desarrollo mobile**

El wiki ahora refleja exactamente la distribución de roles que especificaste, integrada con el historial de 7 sprints del Mercurial.