### Documento Plan de Pruebas

[Plan de Pruebas de AlLado](https://drive.google.com/file/d/1QlsntzO1HhoWeQW3NUZi-1efouC7lyrZ/view?usp=drive_link)
### Plantilla de Casos de Prueba

[Planilla de Casos de Prueba](https://docs.google.com/spreadsheets/d/1Y82Ia6SS0SzX7E3my_P3z5BgZjagfftz_FIoxCRGSMk/edit?usp=drive_link) 

### Reportes de Bugs

[Reporte de Bugs de AlLado](https://docs.google.com/spreadsheets/d/149oPuULUnzJYKlzd5cjcxGzmTKzwTvBOrQDWHCBOpVc/edit?usp=drive_link) 

> **Evidencias E2E — Sprint 4:** [documentación](https://drive.google.com/drive/folders/1N81isbETkTemKu2xZkTRyndzC3OLemrO) · [evidencias](https://drive.google.com/drive/folders/1EzkdOHc9sFyKv6p1HXZrsIekSRmLLDIl) · suite `Testing/e2e-playwright/` · **7/7 PASS**.

---

## 1. Información General y Equipo

- **Proyecto:** Plataforma web AlLado de bolsa de trabajo vecinal.
- **Organización de desarrollo:** Equipo de Práctica Profesionalizante 2.
- **Stakeholders:** Comunidad barrial, empleadores y trabajadores del barrio.
- **Versión del plan:** Sprint 4.
- **Tecnologías previstas/documentadas:** Frontend React/Next o equivalente, backend Java Spring Boot, PostgreSQL y API REST/JSON. Confirmar versiones y repositorio antes de ejecutar las suites.

### Matriz de Roles y Responsabilidades

| Integrante | Rol en esta estrategia | Módulo o responsabilidad prevista |
| --- | --- | --- |
| Silvio Riveros | Coordinación / QA | Estrategia, criterios de suspensión y salida, revisión del milestone. |
| Chiara Madera | QA frontend / accesibilidad | Casos UI/E2E, teclado, foco y revisión WCAG. |
| Williams Gonzalez | QA API / datos | Casos REST, Postman/Newman y base de datos QA. |
| Julio Lasa | QA backend / seguridad | Casos JUnit/Mockito, cobertura y autorización. |

---

## 2. Alcance de las Pruebas

### Módulos Incluidos (In Scope)

- **Autenticación y autorización:** registro, inicio de sesión, roles y acceso por permisos; tratamiento seguro de credenciales.
- **Oportunidades laborales:** publicación, límites de planes, exclusividad y búsqueda/filtrado.
- **Postulaciones e historial:** creación, límites, transiciones permitidas e integridad del historial según requisitos vigentes.
- **Perfiles:** visualización y protección de datos de contacto según usuario y relación con la oportunidad.
- **Comunidad:** valoraciones, reseñas, foros y moderación, conforme a los casos de prueba definidos.
- **Notificaciones:** listado, marcado individual/masivo y contador.
- **Administración:** acceso por rol, comunicados y funciones administrativas previstas en el plan.

### Exclusiones Explícitas (Out of Scope)

- Pasarelas de pago reales y envíos externos push/WhatsApp: no se acredita su integración ni se los incluye en estas ejecuciones.
- Carga masiva e infraestructura: la medición básica propuesta de latencia en API no sustituye una prueba de estrés.
- Pruebas nativas Android en dispositivos físicos: las auditorías documentadas son web en escritorio o viewport móvil; una emulación web no verifica una app Android.


---

## 3. Estrategia y Tipos de Pruebas

- **Pirámide:** pruebas unitarias/de integración backend como base; contrato HTTP/API en la capa intermedia; flujos UI/E2E críticos en la cúspide.
- **Funcionales y de integración:** comparar resultados observados con criterios de aceptación, distinguiendo test automatizado y caso de negocio.
- **API REST:** verificar códigos, cuerpo, autorización y escenarios negativos sobre un entorno QA reproducible.
- **Seguridad y roles:** probar acceso permitido y denegado; no incluir tokens, contraseñas ni datos personales en evidencias públicas.
- **Accesibilidad:** combinar axe-core y Lighthouse con revisión manual de teclado, foco, nombre accesible y contraste; no inferir conformidad WCAG de un puntaje.
- **Regresión:** repetir los casos afectados tras una corrección y guardar fecha, versión y evidencia nueva.
- **Cobertura:** consultar JaCoCo para backend cuando esté disponible; cobertura de líneas no equivale a cobertura de requisitos.

---

## 4. Criterios de Aceptación, Suspensión y Reanudación

- **Aceptación/salida propuesta:** casos críticos ejecutados y trazados a evidencia; cero defectos bloqueantes o críticos abiertos; defectos altos corregidos y re-verificados; integridad funcional comprobada en el alcance acordado. **Estado actual: cierre no acreditado**; los 52 casos de la planilla central continúan `PENDIENTE` hasta conciliación individual.
- **Suspensión:** indisponibilidad de backend o base QA que impida una proporción significativa de casos (umbral propuesto: más del 25 %); fallo de autenticación que bloquee flujos dependientes; pérdida o corrupción de datos de prueba.
- **Reanudación:** restaurar entorno, verificar la corrección y superar smoke tests de las áreas afectadas; registrar qué casos se vuelven a ejecutar y cuáles siguen bloqueados.

---

# Estrategia de Automatización de Pruebas — AlLado

## 1. Pirámide de Testing y Distribución de Capas

La distribución ilustra **tipos de evidencia distintos**, no cantidades intercambiables de casos aprobados:

```text
             / UI / E2E \           Playwright: 7 PASS (4 CRUD + 3 P1)
            /------------\
           / API / REST   \         Postman: 5 casos PASÓ en planilla; Newman integral sin acreditar
          /----------------\
         / Backend / unit.  \       JUnit: corrida de 218 tests referida; 5/6 criterios PASS
        /--------------------\
       Accesibilidad: revisión transversal, con hallazgos y pendientes
```

### Detalle de la Pirámide por Capa

| Capa | Qué se prueba | Herramienta documentada | Resultado registrado y límite |
| --- | --- | --- | --- |
| **Base: Backend (AUT-BE)** | Servicios, validaciones, contratos HTTP y roles. | JUnit 5, Mockito, MockMvc; JaCoCo para cobertura. | Planilla: AUT-BE-01 a 05 `PASS`, AUT-BE-06 `FALLA`. Refiere otra corrida de 218 tests sin fallos (commit `b78a0b6`, 01/11/2026); faltan reportes originales aquí. |
| **Centro: API (AUT-API)** | HTTP, CRUD y negativos contra servidor. | Postman y Newman. | Cinco criterios AUT-API `PASÓ` con referencias de evidencia en planilla; no se comprobó ejecución integral Newman. El número de requests de una colección no es número de casos aprobados. |
| **Cúspide: UI / E2E** | Flujos de usuario. | Playwright, TypeScript y POM. | **7/7 PASS** en `Testing/e2e-playwright/` (10/11/2026): 3 flujos CRUD + retiro de postulación + 3 casos P1. Reporte HTML, JUnit, 12 capturas y trace del fallo deliberado en `results/`. PR [#121](https://github.com/SilvioAlfredo/Proyecto_AlLado/pull/121), commit `ef351dc`. |
| **Transversal: Accesibilidad** | Pantallas y recorridos web. | axe-core, Lighthouse y checklist manual. | axe ampliado: 94 combinaciones con resultado, 83 con infracciones; checklist: 5 aprobados, 3 fallidos, 2 pendientes. No acredita WCAG 2.2 AA. |

### Actualización E2E — 10/11/2026

- Suite oficial: **`Testing/e2e-playwright/`** (Playwright Test + TypeScript + POM).
- Resultado: **7/7 PASS** — 3 flujos CRUD, retiro de postulación (Delete) y 3 casos P1.
- Evidencia: `Testing/e2e-playwright/results/` (reporte HTML, JUnit, JSON, 12 capturas, log y trace del fallo deliberado).
- PR mergeado: [#121](https://github.com/SilvioAlfredo/Proyecto_AlLado/pull/121) · commit `ef351dc`.
- Planilla: 361 IDs, 18 columnas y 7 casos E2E (PR [#123](https://github.com/SilvioAlfredo/Proyecto_AlLado/pull/123)).
- Drive: [documentación](https://drive.google.com/drive/folders/1N81isbETkTemKu2xZkTRyndzC3OLemrO) · [evidencias](https://drive.google.com/drive/folders/1EzkdOHc9sFyKv6p1HXZrsIekSRmLLDIl).

---

## 2. Guía de Ejecución y Prerrequisitos (Entorno de Trabajo)

**La carpeta de esta entrega contiene documentos, no el código fuente ni el entorno QA.** Estos comandos son una guía tomada del material del proyecto: verificar nombres de archivos, scripts, versiones, ubicación de reportes y datos de prueba en el repositorio real antes de ejecutarlos. No se afirma que se ejecutaron para preparar esta wiki.

### Prerrequisitos

- JDK 21 y Node.js >= 20 según la guía de Sprint 4; comprobar versiones efectivas del proyecto.
- PostgreSQL QA aislado y datos semilla reproducibles para pruebas que lo requieran; nunca usar producción.
- Backend/frontend en ejecución cuando correspondan; credenciales de prueba fuera de la wiki.
- Newman y reporter HTML para API; navegador Chromium de Playwright instalado para E2E y axe.

### Comandos de Consola por Capa

#### A. Backend (JUnit 5 + Mockito + JaCoCo)

```bash
# Desde la raíz del repositorio de código, si existe Backend/ y el wrapper Maven
cd Backend
./mvnw test
./mvnw test jacoco:report
# Revisar target/surefire-reports/ y target/site/jacoco/index.html
```

#### B. API (Postman + Newman CLI)

```bash
# Ajustar rutas a la colección y el entorno QA reales; iniciar antes el backend
newman run Postman_Collection.json \
  --environment Postman_Environment_QA.json \
  --reporters cli,html,junit \
  --reporter-html-export newman-report.html \
  --reporter-junit-export newman-results.xml
```

#### C. End-to-End (Playwright + POM)

```bash
cd Testing/e2e-playwright
npm install
npx playwright install chromium

# Frontend QA en http://localhost:3001 y backend en http://localhost:8081
# (NEXT_PUBLIC_API_URL se fija al compilar el frontend)
E2E_BASE_URL=http://localhost:3001 \
E2E_API_URL=http://localhost:8081 \
npx playwright test

# Reporte HTML: results/html-report/index.html
npx playwright show-report results/html-report
```

La suite completa y su evidencia están documentadas en `Testing/e2e-playwright/README.md` y `results/EJECUCION.md`.

#### D. Accesibilidad (axe-core + Lighthouse)

```bash
# Desde el directorio que efectivamente contiene auditar.mjs
node auditar.mjs sesion trabajador  # si se auditan rutas protegidas
node auditar.mjs sesion empleador
node auditar.mjs sesion admin
node auditar.mjs
node auditar.mjs reporte
# Lighthouse: conservar URL, viewport, fecha, versión y PDF de cada corrida
```
---

## 3. Matriz de Trazabilidad de Requisitos

La cadena a completar es **HU / CA → RF → caso (TC) → test asociado → resultado fechado → evidencia → defecto/Issue**, cuando corresponda. `PASS` del test asociado **no** cambia automáticamente el estado del caso de negocio en la planilla central.

| HU / CA | RF | Caso (TC) | Test asociado (referencia documental) | Resultado documentado | Bug / pendiente |
| --- | --- | --- | --- | --- | --- |
| HU-01 CA-01 | RF-04 | TC-D-001 | `OportunidadControllerContractTest::empleadorSiPuedePublicar` | PASS del test asociado en matriz | Conciliar TC y evidencia. |
| HU-02 CA-02 | RF-13 | TC-LIM-002 | `PostulacionLimiteTest::postulacionEnVentanaExclusividadPro` | PASS del test asociado en matriz | Conciliar TC y evidencia. |
| HU-04 CA-01 | RF-01 | TC-AUT-BE-04 | `AuthServiceImplTest::contrasenaSieteCaracteresRechazada` | PASS del test asociado en matriz | Conciliar TC y evidencia. |
| HU-06 CA-01 | RF-05 | TC-LIM-004 | `ValoracionServiceImplTest::puntuacionCeroSeisRechazadas` | PASS solo para límites de puntuación | Inmutabilidad de reseña sin acreditar en esa capa. |
| HU-08 CA-01 | RF-08 | TC-DB-005 | Verificación SQL manual prevista. | PENDIENTE | Revisar discrepancia del estado CANCELADA en requisitos/modelo. |
| HU-09 CA-01 | RF-11/12 | TC-PERF-002 | `notificaciones.spec.ts` (asociación propuesta). | PENDIENTE | Comprobar test, tiempo y evidencia. |
| Autorización | RF-10 | TC-AUT-BE-03 | `AdminDashboardSecurityTest::trabajadorSinAccesoAdminEs403` | PASS del test asociado en matriz | Conciliar TC y evidencia. |
| Backend, remuneración | RF-04 | AUT-BE-06 | Pruebas de validación de remuneración por capa. | **FALLA** en planilla backend | Servicio acepta cero/negativos aunque DTO HTTP rechace; requiere corrección y retest. |
| Accesibilidad | Transversal | TC-ACC-001 | Auditorías axe y revisión manual. | Infracciones confirmadas; revisión incompleta | Issues publicados no comprobados. |

---

## 4. Accesibilidad WCAG 2.2 AA

La evaluación combina cortes que no deben sumarse ni presentarse como una certificación de conformidad:

### Métricas Globales de Accesibilidad

- **Lighthouse:** 91/100 en accesibilidad del **inicio público móvil**, auditoría histórica del 19/10/2026; no representa todas las pantallas.
- **axe-core ampliado (29/10/2026):** 73 rutas × 2 viewports = 146 combinaciones planificadas; 36 omitidas, 110 intentadas, **94 con resultado axe** de 55 rutas (83 con infracciones, 11 sin infracciones confirmadas pero con verificaciones inconclusas), y 16 fallidas antes de axe. Seis tipos de reglas presentaron infracciones; las repeticiones no son bugs independientes.
- **Checklist manual (01/11/2026):** 10 puntos, 5 aprobados, 3 fallidos y 2 pendientes; cobertura parcial.
- **Conclusión:** hay defectos y comprobaciones abiertas. **No se acredita conformidad WCAG 2.2 AA.**

### Defectos Principales Reportados

| Código local | Hallazgo documentado | Referencia WCAG | Estado / evidencia |
| --- | --- | --- | --- |
| AXE-C01 | Contraste de texto en cabecera de administración (`/admin/comunicados`, escritorio; 4,07:1). | 1.4.3 (AA) | Confirmado en informe; Issue GitHub no comprobada. |
| AXE-C02 | Selector sin nombre accesible (`/admin/publicaciones`, escritorio). | 4.1.2 (A) | Confirmado en informe; Issue GitHub no comprobada. |
| AXE-C03 | Contraseña sin nombre accesible (`/empleador/perfil`, escritorio). | 4.1.2 (A) | Confirmado en informe; Issue GitHub no comprobada. |
| A11Y-01 | Imagen sin alternativa textual en inicio móvil histórico. | 1.1.1 (A) | Observación Lighthouse; sin retest comparable acreditado. |
| A11Y-02/03 | Contraste insuficiente en cabecera y contenido del inicio histórico. | 1.4.3 (AA) | Observación Lighthouse; sin retest comparable acreditado. |

---

## 5. Documentación de Evidencia de Pruebas

La evidencia debe relacionar **caso, ejecución, resultado y artefacto**. Un estado de una planilla no demuestra por sí solo que todos los casos relacionados se ejecutaron.

### 6.1. Tipo de Evidencia por Capa

| Capa | Evidencia  | Video |
| --- | --- | --- |
| Backend | [Plantilla Backend](https://docs.google.com/spreadsheets/d/1_XEAJ7XXB6x9-zXIGncXQVUJMzCUmEkyPJjMa_K0Aps/edit?usp=drive_link). | [Link](https://drive.google.com/file/d/1kHAgYchwpXoFkH5_UEl6Nti6Z13xHzXb/view?usp=drive_link) |
| API | [Planilla API](https://docs.google.com/spreadsheets/d/1uQV_dEze55aU7qonkqlfVjPQStEeupruTyEOftGUnlE/edit?usp=drive_link) | [Link](https://drive.google.com/file/d/1aNCtZEJEwMZbmcFGoScLc-mjT0ZdTbkI/view?usp=drive_link) |
| E2E | [Planilla E2E](https://docs.google.com/spreadsheets/d/1LfcThVseJR-_LLlAropjGyvWkJ661CcP4qYwfv3MJHY/edit?usp=drive_link). |[Link](https://drive.google.com/file/d/1HD5gO33xr2Ce2vj4agHo8yZo0kf1dFNN/view?usp=drive_link)|
| Accesibilidad | [Informe](https://drive.google.com/file/d/1CRmx4Xet3BebpbmBV2ve9f5kpkgX1w3l/view?usp=drive_link), [checklist](Entrega_AlLado_Sprint4/AlLado_Sprint4_Checklist_Accesibilidad.xlsx) y [PDF Lighthouse](https://drive.google.com/file/d/1Wqi6HDGxABymdOooRMoFX_1DABhewzWU/view?usp=drive_link). | [Link](https://drive.google.com/file/d/1bzH63Y6c4XaGFU7g6k9uO47xfuPPLyvi/view?usp=drive_link) |
| Defectos y trazabilidad | [Matriz](https://docs.google.com/spreadsheets/d/1J42OJj_RgvnTFseuu2S3XzM814aThB58dQgNkTo-0Bs/edit?usp=drive_link) y [milestone](https://drive.google.com/file/d/1s4UPL8UBAD-9IaB6kYjgOTAM7kwR2Cs5/view?usp=drive_link). |[Link](https://drive.google.com/file/d/1Bh0LnwC49mIS4sp1c2P0XOL4-hQMn7bR/view?usp=drive_link)|

### 6.2. Contenido Mínimo de la Evidencia

- ID de caso y requisito/HU, escenario, resultado esperado y resultado observado.
- Estado `PASS`, `FAIL`, `PENDIENTE` o `BLOCKED`; distinguir fallos deliberados de fallos del producto.
- Fecha/hora, ambiente, versión o commit, responsable y herramienta/versión.
- Enlace al reporte, captura o log pertinente; salida y código de salida para una ejecución reproducible.
- Número real de Issue si existe, estado de corrección y resultado de revalidación.

---

## 6. Matriz de Riesgos del Proceso de QA

| ID | Riesgo | Impacto / probabilidad estimados | Mitigación y evidencia de cierre |
| --- | --- | --- | --- |
| R-QA-01 | Backend o BD QA indisponible durante Newman/Playwright. | Alto / media. | Smoke/health check antes de correr; registrar bloqueo y repetir al restaurar entorno. La existencia de `/actuator/health` debe verificarse en el proyecto. |
| R-QA-02 | Requisito y código difieren (p. ej., remuneración cero/negativa a nivel servicio). | Alto / media. | Abrir defecto con reproducción, corregir y repetir test de servicio y API; AUT-BE-06 sigue FALLA en la planilla. |
| R-QA-03 | Automatización de accesibilidad incompleta o inconclusa. | Alto / alta. | Repetir los 16 bloqueos, cubrir rutas omitidas, resolver inconclusos y completar revisión manual; no declarar conformidad prematura. |
| R-QA-04 | E2E inestable o evidencia de ejecución ausente. | Medio / media. | Esperas por estados observables, datos QA aislados y conservación de traces/reportes; distinguir FAIL intencional. |
| R-QA-05 | Inconsistencia entre planilla central y planillas de ejecución; enlaces no accesibles. | Alto / alta. | Conciliar los 52 casos por ID, fecha y build; comprobar todos los enlaces Drive desde la cuenta del docente antes del cierre. |

**Cierre pendiente:** conciliar casos, adjuntar reportes originales disponibles, verificar Issues y enlaces Drive, completar accesibilidad y aplicar los criterios de salida del milestone.
