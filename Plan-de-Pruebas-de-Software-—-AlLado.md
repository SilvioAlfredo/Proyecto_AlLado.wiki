### **Documento Plan de Pruebas**



### **Plantilla de Casos de Prueba**



### Reportes de Bugs



* * *

## 1. Información General y Equipo

[](#1-información-general-y-equipo)

* **Proyecto:** Plataforma web AlLado de bolsa de trabajo vecinal.
* **Organización de Desarrollo:** Equipo de Práctica Profesionalizante 2.
* **Cliente / Stakeholder:** Comunidad barrial, empleadores y trabajadores del barrio.
* **Versión del Plan:** 1.0.0 (Sprint 4).
* **Stack Tecnológico:** Frontend con React/Next o equivalente, backend con Java Spring Boot, persistencia con PostgreSQL y servicios REST/JSON.

### Matriz de Roles y Responsabilidades

[](#matriz-de-roles-y-responsabilidades)

| Integrante | Rol Principal | Módulo Asignado para Casos y Ejecución |
| ---------- | ------------- | -------------------------------------- |
| **Silvio Riveros** | Líder de Proyecto / QA Manager | Estrategia general, criterios de suspensión/salida y aprobación del milestone Sprint 4 |
| **Chiara Madera** | QA Lead / Automatización Frontend | UI/E2E con Playwright, auditoría de accesibilidad y validación WCAG 2.2 |
| **Julio Lasa** | QA Engineer / Automatización API | Colección Postman + Newman, pruebas de integración REST y rendimiento básico |
| **Williams Gonzalez** | QA Engineer / Backend Testing | Pruebas unitarias e integración con JUnit 5 + Mockito, JaCoCo y seguridad |

* * *

## 2. Alcance de las Pruebas

[](#2-alcance-de-las-pruebas)

### Módulos Incluidos (In Scope)

[](#módulos-incluidos-in-scope)

* **Autenticación y Autorización:** Registro, login JWT, roles (ADMIN, EMPLEADOR, TRABAJADOR), ocultación de contraseñas y control RBAC.
* **Gestión de Oportunidades Laborales:** Publicación de ofertas, límites plan Freemium vs Pro, ventanas de exclusividad y filtrado.
* **Postulaciones e Historial:** Máquina de estados inmutable (PENDIENTE → SELECCIONADA → COMPLETADA / RETIRADA), postulaciones por oportunidad y límites.
* **Perfiles y Proyección de Datos:** Enmascaramiento de datos de contacto vecinales según relación del usuario con la oferta.
* **Comunidad y Valoraciones:** Sistema de calificaciones, reseñas inmutables, foros barriales y reportes de moderación.
* **Notificaciones:** Notificaciones internas, marcado individual/masivo y conteo de pendientes.
* **Panel de Administración:** Gestión de comunicados, verificación de aportes/donaciones y concesión del plan PRO.

### Exclusiones Explícitas (Out of Scope)

[](#exclusiones-explícitas-out-of-scope)

* **Pasarelas de Pago Reales:** No se utiliza integración con servicios de pago en vivo; la validación se realiza manualmente con transferencias bancarias verificadas.
* **Notificaciones Push y WhatsApp Externas:** Módulo no incluido en la arquitectura backend actual.
* **Pruebas de Carga Masiva e Infraestructura:** No se ejecutan pruebas de estrés con JMeter; se mide latencia básica en Postman con umbral < 500 ms.
* **Pruebas Nativas Android Dispositivos Físicos:** Se valida con emulación móvil web (Pixel 5) en Playwright.

* * *

## 3. Estrategia y Tipos de Pruebas

[](#3-estrategia-y-tipos-de-pruebas)

* **Enfoque general:** estrategia de verificación basada en la Pirámide de Pruebas, priorizando pruebas rápidas, deterministas y de baja latencia en la base.
* **Pruebas Funcionales y de Integración:** validación de flujos end-to-end entre frontend y backend con datos de prueba representativos.
* **Pruebas de API REST:** ejecución y validación de endpoints, códigos HTTP, payloads y escenarios negativos con Postman/Newman.
* **Pruebas de Seguridad y Roles:** validación de permisos por perfil (ADMIN, EMPLEADOR, TRABAJADOR), JWT, RBAC y ocultamiento de información sensible.
* **Pruebas de Accesibilidad:** evaluación WCAG 2.2 AA con axe-core, Lighthouse y revisión manual de foco, teclado y contraste.
* **Pruebas de Regresión:** reejecución de casos críticos luego de correcciones o cambios funcionales.
* **Cobertura de código:** uso de JaCoCo para backend, con seguimiento del porcentaje de ejecución y cobertura de controllers/services.

* * *

## 4. Criterios de Aceptación, Suspensión y Reanudación

[](#4-criterios-de-aceptación-suspensión-y-reanudación)

* **Criterios de Aceptación:**
    * 100% de las funcionalidades críticas probadas.
    * 0 defectos críticos o bloqueantes abiertos.
    * Defectos de prioridad alta corregidos y re-verificados.
    * Integridad funcional y transaccional en la capa backend y API.
    * Comportamiento correcto en distintas vistas y dispositivos.
* **Criterios de Suspensión:**
    * Fallo del backend o de la base de datos que impida ejecutar más del 25% de los casos de prueba.
    * Error de autenticación en `/auth/login` que bloquee la emisión de JWT.
    * Detección de pérdidas o corrupción de datos durante la ejecución.
* **Criterios de Reanudación:** corrección verificada del error, entorno restaurado y ejecución exitosa de smoke tests sobre el área afectada.

* * *

# Estrategia de Automatización de Pruebas — AlLado

[](#estrategia-de-automatización-de-pruebas--allado)

## 1. Pirámide de Testing y Distribución de Capas

[](#1-pirámide-de-testing-y-distribución-de-capas)

Nuestra estrategia de verificación y validación sigue el modelo de la Pirámide de Automatización, priorizando pruebas rápidas y estables en la base (backend), validando contratos y comunicación en el centro (API) y reservando la parte superior para los flujos críticos de negocio (UI/E2E).

```text
               / \ 
              /   \       Cúspide: UI / E2E (Playwright + POM) -> 7 Flujos Críticos
             /-----\
            /       \     Centro: API / Caja Negra (Postman + Newman) -> 41 Requests
           /---------\
          /           \   Base: Backend / Unitarias e Integración (JUnit 5 + Mockito + JaCoCo) -> 218 Tests
         /-------------\
```

### Detalle de la Pirámide por Capa

[](#detalle-de-la-pirámide-por-capa)

| Capa de la Pirámide | Qué se prueba en AlLado | Herramienta | Cantidad / Cobertura |
| ------------------- | ---------------------- | ----------- | -------------------- |
| **Base: Backend (AUT-BE)** | Lógica interna, servicios, controladores, reglas de negocio, validaciones y seguridad | JUnit 5 + Mockito + JaCoCo | **218 tests** (mínimo exigido: 180) |
| **Centro: API (AUT-API)** | Contrato HTTP, códigos de estado, payloads JSON, CRUD y escenarios negativos | Postman + Newman CLI | **41 requests** en 27 carpetas |
| **Cúspide: UI / E2E (AUT-E2E)** | Flujos críticos de usuario: autenticación, oportunidades, postulaciones, notificaciones y administración | Playwright + POM | **7 flujos críticos** |
| **Transversal: Accesibilidad (ACC)** | Cumplimiento de WCAG 2.2 AA en pantallas principales | axe-core + Lighthouse + auditoría manual | **73 pantallas auditadas** |

* * *

## 2. Guía de Ejecución y Prerrequisitos (Entorno de Trabajo)

[](#2-guía-de-ejecución-y-prerrequisitos-entorno-de-trabajo)

Para garantizar la reproducibilidad técnica de la suite de pruebas, cualquier integrante del equipo puede ejecutar los casos siguiendo estas instrucciones.

### Prerrequisitos

[](#prerrequisitos)

* **Java Development Kit (JDK):** versión 21.
* **Node.js:** versión >= 20.x.
* **Herramientas Globales npm:** `npm install -g newman newman-reporter-html`.
* **Navegadores:** Chromium instalado mediante `npx playwright install chromium`.
* **Base de datos de QA:** PostgreSQL cargada con la semilla `datos/seed_tc_db_005.sql`.

### Comandos de Consola por Capa

[](#comandos-de-consola-por-capa)

#### A. Backend (JUnit 5 + Mockito + JaCoCo)

[](#a-backend-junit-5--mockito--jacoco)

```bash
cd Backend

# Ejecución de toda la suite
./mvnw test

# Ejecución de tests clave del entregable Sprint 4
./mvnw test -Dtest=AuthControllerTest,OportunidadControllerContractTest,AdminDashboardSecurityTest,AuthServiceImplTest,ValoracionServiceImplTest,PostulacionLimiteTest

# Generación de reporte de cobertura JaCoCo
./mvnw test jacoco:report

# Reporte HTML: target/site/jacoco/index.html
```

#### B. API (Postman + Newman CLI)

[](#b-api-postman--newman-cli)

```bash
# Backend activo en http://localhost:8081 con base QA cargada
cd AlLado

# Colección completa con reporte HTML
newman run Postman_Collection.json \
  --environment Postman_Environment_QA.json \
  --reporters cli,html \
  --reporter-html-export plan_de_pruebas/entrega-completa/03_API_Postman/report/newman-report.html

# Exportar resultados JUnit XML para CI/CD
newman run Postman_Collection.json \
  --environment Postman_Environment_QA.json \
  --reporters junit \
  --reporter-junit-export plan_de_pruebas/entrega-completa/03_API_Postman/report/newman-results.xml
```

#### C. End-to-End (Playwright + POM)

[](#c-end-to-end-playwright--pom)

```bash
cd plan_de_pruebas/entrega-completa/04_E2E_Playwright

# Instalar dependencias
npm install

# Ejecutar suite E2E en modo headless
npx playwright test

# Visualizar el reporte HTML interactivo
npx playwright show-report results/playwright-report
```

#### D. Accesibilidad (axe-core + Lighthouse)

[](#d-accesibilidad-axe-core--lighthouse)

```bash
cd Testing/Accesibilidad

# Generar sesiones de prueba para pantallas protegidas
node auditar.mjs sesion trabajador
node auditar.mjs sesion empleador
node auditar.mjs sesion admin

# Ejecutar auditoría automatizada en escritorio y mobile
node auditar.mjs
node auditar.mjs reporte
```

* * *

## 3. Matriz de Trazabilidad de Requisitos

[](#3-matriz-de-trazabilidad-de-requisitos)

La siguiente matriz conecta los requerimientos de negocio (HU/CA y RF), sus casos de prueba, la automatización asociada y los defectos reportados.

| HU / CA | RF | Caso (TC) | Test Automatizado (archivo::nombre) | Resultado | Bug Asociado |
| ------- | -- | --------- | ----------------------------------- | --------- | ------------ |
| HU-01 CA-01 | RF-04 | TC-D-001 | `web/OportunidadControllerContractTest.java::empleadorSiPuedePublicar` | PASS | — |
| HU-01 CA-02 | RF-13 | TC-LIM-001 | `service/trabajo/impl/OportunidadProyeccionTest.java::limitePublicacionesFreemium` | PASS | — |
| HU-02 CA-02 | RF-13 | TC-LIM-002 | `service/trabajo/impl/PostulacionLimiteTest.java::postulacionEnVentanaExclusividadPro` | PASS | — |
| HU-03 CA-01 | RF-02 | TC-COB-001 | `Postman_Collection.json::Trabajadores - Obtener perfil trabajador` | PENDIENTE | — |
| HU-04 CA-01 | RF-01 | TC-LIM-003 | `service/auth/impl/AuthServiceImplTest.java::contrasenaSieteCaracteresRechazada` | PASS | — |
| HU-04 CA-01 | RF-01 | TC-AUT-BE-04 | `service/auth/impl/AuthServiceImplTest.java::contrasenaSieteCaracteresRechazada` | PASS | — |
| HU-05 CA-01 | RF-03 | TC-G-001 | `web/EmpleadorControllerSecurityTest.java::perfilEmpleadorTelefonoEnmascarado` | PENDIENTE | — |
| HU-06 CA-01 | RF-05 | TC-LIM-004 | `service/comunidad/impl/ValoracionServiceImplTest.java::puntuacionCeroSeisRechazadas` | PASS | TC-SEC-002 |
| HU-07 CA-01 | RF-06 | TC-PERF-001 | `Postman_Collection.json::Oportunidades - Listar con paginación y filtro` | PENDIENTE | — |
| HU-07 CA-01 | RF-06 | TC-COB-003 | `Postman_Collection.json::Oportunidades - Listar con paginación y filtro` | PENDIENTE | — |
| HU-08 CA-01 | RF-08 | TC-DB-005 | `datos/seed_tc_db_005.sql (verificación SQL manual)` | PENDIENTE | Modelo no tiene estado CANCELADA |
| HU-09 CA-01 | RF-11/12 | TC-PERF-002 | `tests/notificaciones.spec.ts` | PENDIENTE | AL-TEST-005 |
| HU-09 CA-01 | RF-11/12 | TC-COB-004 | `tests/notificaciones.spec.ts` | PENDIENTE | AL-TEST-005 |
| HU-09 | RF-11/12 | TC-NOTIF-001 | `Postman_Collection.json::Comunidad / Notificaciones - Marcar una leída` | PENDIENTE | AL-TEST-005 |
| HU-09 | RF-11/12 | TC-NOTIF-002 | `Postman_Collection.json::Comunidad / Notificaciones - Marcar todas leídas` | PENDIENTE | AL-TEST-005 |
| HU-09 | RF-11/12 | TC-NOTIF-003 | `tests/notificaciones.spec.ts` | PENDIENTE | AL-TEST-005 |
| HU-09 | RF-11/12 | TC-NOTIF-004 | `Postman_Collection.json::Comunidad / Notificaciones - Listar del titular` | PENDIENTE | AL-FE-008 |
| HU-09 | RF-11/12 | TC-NOTIF-005 | `Postman_Collection.json::Comunidad / Notificaciones - Contar pendientes` | PENDIENTE | — |

* * *

## 4. Accesibilidad WCAG 2.2 AA

[](#4-accesibilidad-wcag-22-aa)

La evaluación de accesibilidad combinó la automatización con `@axe-core/playwright` y auditorías de rendimiento/accesibilidad con Google Lighthouse en 73 vistas del frontend.

### Métricas Globales de Accesibilidad

[](#métricas-globales-de-accesibilidad)

* **Pantallas Auditadas:** 73 vistas estáticas y dinámicas (escritorio y mobile web).
* **Puntuación Global Lighthouse:** 91 / 100 (Categoría Accesibilidad).
* **Violaciones Confirmadas (axe-core):** 40 hallazgos automáticos.
* **Checklist Manual QA:** 10 puntos de verificación WCAG (foco, teclado, lectores) integrados en el plan.

### Defectos Principales Reportados (Issues ACC-01 a ACC-05)

[](#defectos-principales-reportados-issues-acc-01-a-acc-05)

| Código | Defecto de Accesibilidad | Criterio WCAG Afectado | Impacto / Gravedad | Issue GitHub |
| ------ | ------------------------ | --------------------- | ------------------ | ----------- |
| **ACC-01** | Contraste insuficiente en el texto secundario de las tarjetas de trabajo y etiquetas de sector. | WCAG 2.2 1.4.3 Contraste (Mínimo). | Alto (Moderado) | `AL-ACC-001` |
| **ACC-02** | Ausencia del atributo `alt` descriptivo en las imágenes de perfil e ítems del portafolio. | WCAG 2.2 1.1.1 Contenido no textual. | Crítico | `AL-ACC-002` |
| **ACC-03** | Salto jerárquico incorrecto en la estructura de encabezados (`<h1>` a `<h3>`) en el panel de administración. | WCAG 2.2 1.3.1 Info y Relaciones. | Medio | `AL-ACC-003` |
| **ACC-04** | Los campos de selección de categoría y barrio carecen de etiqueta `<label>` explícita. | WCAG 2.2 4.1.2 Nombre, Función, Valor. | Alto | `AL-ACC-004` |
| **ACC-05** | Pérdida del indicador visual de foco (focus ring) en botones de postulación rápida al navegar con teclado. | WCAG 2.2 2.4.7 Foco Visible. | Alto | `AL-ACC-005` |

* * *

## 5. Artefactos y Documentación Viva

[](#5-artefactos-y-documentación-viva)

Toda la documentación y evidencias de ejecución están organizadas en la estructura de carpetas del repositorio central:

```text
plan_de_pruebas/entrega-completa/
├── 01_Planilla_TestCases/
│   └── planilla_test_cases_actualizada.md     # Catálogo unificado de 19 columnas
├── 02_Backend/
│   ├── target/surefire-reports/               # Reportes XML/TXT de JUnit 5
│   └── target/site/jacoco/index.html         # Cobertura de código JaCoCo
├── 03_API_Postman/
│   ├── Postman_Collection.json                 # Colección CRUD con 41 requests
│   ├── Postman_Environment_QA.json             # Variables de entorno QA
│   └── report/newman-report.html              # Reporte visual de Newman
├── 04_E2E_Playwright/
│   ├── tests/                                 # 6 archivos de prueba (7 flujos)
│   ├── pages/                                 # Page Objects (POM)
│   └── results/playwright-report/             # Traces, screenshots y videos
├── 05_Accesibilidad/
│   ├── auditar.mjs                            # Script automatizado axe-core
│   └── reporte-accesibilidad/resumen.json     # Resultado de las 73 pantallas
└── 06_Trazabilidad_Matriz/
    ├── Testing.md                             # Documento maestro Wiki IEEE 829
    ├── Matriz_Trazabilidad_Sprint4.md          # Matriz extendida de trazabilidad
    └── MILESTONE_SPRINT4.md                   # Estado del entregable y Kanban
```

* * *

## 6. Documentación de Evidencia de Pruebas

[](#6-documentación-de-evidencia-de-pruebas)

La evidencia de pruebas es uno de los entregables fundamentales del plan porque permite demostrar trazabilidad, reproducibilidad y cumplimiento del proceso de validación. Cada prueba ejecutada debe quedar asociada a su artefacto, su resultado, la fecha de ejecución y la persona responsable de la verificación.

### 6.1. Tipo de Evidencia por Capa

[](#61-tipo-de-evidencia-por-capa)

| Capa | Evidencia Requerida | Formato | Uso en QA |
| ---- | ------------------- | ------- | --------- |
| **Backend** | Reportes de ejecución de tests, cobertura y logs de integración | XML, TXT, HTML | Validación funcional, regresión y análisis de cobertura |
| **API** | Colección ejecutada, resultados de requests y reportes de Newman | JSON, HTML, XML | Verificación de contratos, status codes y payloads |
| **E2E** | Evidencias visuales, traces, screenshots y vídeos | HTML, PNG, MP4, JSON | Validación de flujos de usuario y análisis de fallos |
| **Accesibilidad** | Informe de auditoría con violaciones y score | JSON, HTML, CSV | Cumplimiento WCAG 2.2 AA y seguimiento de defectos |
| **Defectos** | Registro de issues, severidad, resolución y revalidación | Markdown, Jira/GitHub | Control de calidad y cierre de incidencias |

### 6.2. Estructura de Evidencia de Carga y Reportes

[](#62-estructura-de-evidencia-de-carga-y-reportes)

```text
plan_de_pruebas/entrega-completa/
├── 01_Planilla_TestCases/
│   ├── planilla_test_cases_actualizada.md
│   └── evidencia/                         # HS, evidencias de ejecución, matrices
├── 02_Backend/
│   ├── target/surefire-reports/
│   ├── target/site/jacoco/index.html
│   └── logs/                             # logs de ejecución y ejecución manual
├── 03_API_Postman/
│   ├── Postman_Collection.json
│   ├── Postman_Environment_QA.json
│   ├── report/newman-report.html
│   └── report/newman-results.xml
├── 04_E2E_Playwright/
│   ├── tests/
│   ├── pages/
│   ├── results/playwright-report/
│   ├── screenshots/
│   └── videos/
├── 05_Accesibilidad/
│   ├── auditar.mjs
│   ├── reporte-accesibilidad/resumen.json
│   └── reporte-accesibilidad/reporte.html
├── 06_Trazabilidad_Matriz/
│   ├── Testing.md
│   ├── Matriz_Trazabilidad_Sprint4.md
│   ├── MILESTONE_SPRINT4.md
│   └── Defectos_Accesibilidad.md
└── 07_Resumen_Evidencia/
    ├── resumen_ejecucion.md
    ├── checklist_validacion.md
    └── firma_calidad.md
```

### 6.3. Contenido Mínimo de la Evidencia

[](#63-contenido-mínimo-de-la-evidencia)

Cada artefacto de evidencia debe incluir, como mínimo:

* **Identificador del caso de prueba** (TC-XX, AUT-BE-XX, AUT-API-XX, ACC-XX).
* **Nombre del escenario o historia de usuario asociada**.
* **Ambiente de ejecución** (QA, staging o local).
* **Fecha y hora de ejecución**.
* **Resultado esperado y observado**.
* **Captura / screenshot / log / artefacto generado**.
* **Responsable de ejecución**.
* **Estado final** (PASS, FAIL, PENDIENTE, BLOCKED).
* **Relación con issue o bug reportado**.

* * *

## 7. Matriz de Riesgos del Proceso de QA

[](#7-matriz-de-riesgos-del-proceso-de-qa)

| ID Riesgo | Descripción del Riesgo | Impacto | Probabilidad | Estrategia de Mitigación |
| --------- | ---------------------- | ------- | ------------ | ------------------------ |
| **R-QA-01** | **Fallo de servicio en entorno QA:** indisponibilidad del backend o base de datos durante la ejecución de Newman/Playwright. | Alto | Media | Scripts de verificación en el pipeline que comprueban la salud (`/actuator/health`) antes de lanzar las suites. |
| **R-QA-02** | **Inconsistencia Especificación vs. Código:** reglas de negocio que difieren entre la HU y la implementación en backend. | Medio | Alta | Documentación explicita de fallos mediante tests parametrizados y actualización del backlog de issues. |
| **R-QA-03** | **Falsos positivos/negativos en Accesibilidad:** axe-core solo detecta hasta un 40% de los problemas reales. | Medio | Alta | Complementar la auditoría automatizada con checklist manual de QA (casos M01 a M10). |
| **R-QA-04** | **Fragilidad (Flakiness) en pruebas E2E:** tiempos de espera variables en renderizado del frontend. | Medio | Media | Page Object Model (POM), auto-retries y esperas explícitas basadas en estados web. |
