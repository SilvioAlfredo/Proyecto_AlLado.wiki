Documentación de verificación y validación del proyecto **AlLado**. Esta página concentra los entregables del área de pruebas: el plan, los casos con su ejecución y evidencias, y el reporte de defectos con su seguimiento en el tablero de Issues.

## 1. Plan de pruebas

Documento normativo: define alcance, estrategia, criterios de entrada y salida, tipos de prueba,
diseño de casos, métricas y matriz de trazabilidad HU → CA → TC.

Contenido: 141 casos de negocio vigentes, organizados en 16 módulos funcionales, con trazabilidad a
RF, HU y CA, y una sección de evidencias de pruebas automatizadas. Al 22/10/2026 tienen ejecución
registrada 61 de esos casos —todos con su caso en el catálogo, sin identificadores huérfanos—; los 80
restantes quedan diseñados y trazados para el ciclo S2.

[Link](https://drive.google.com/file/d/1g1o750j6leLgioxLzMzEWLLDvos0_FRw/view?usp=sharing)

## 2. Casos de prueba y resultados

La planilla tiene 5 hojas: `Resumen` (portada, totales e índice), `Mapa de IDs` (trazabilidad de las
renumeraciones) y las 3 hojas de casos de negocio: `Frontend E2E (Selenium)`, `API (Postman)` y
`Base de datos`.

Cada fila de resultados registra el caso, sus precondiciones, datos de entrada, pasos, oráculo,
resultado real, **estado** (`PASS` / `FAIL` / `BLOCKED`), evidencia y **observaciones y acciones
correctivas**. Las 59 capturas están embebidas en la misma fila del caso.

[Link](https://docs.google.com/spreadsheets/d/1blNl8n57myHw6u2Sjg7_uXxxx0zD8bL8WygazU9QPto/edit?usp=sharing)

## 3. Reporte de bugs

Contiene la hoja `Bugs` (una fila por defecto registrado, con pasos de reproducción, resultado
esperado y real, evidencia e issue asociado) y la hoja `Escala de severidad`, con las escalas S1–S5
y P1–P4 vigentes del plan.

Los defectos se registran además en el tablero de Issues del repositorio, con etiquetas por
severidad, prioridad, módulo y HU, y citando el caso `TC` que los detectó.

[Link](https://docs.google.com/spreadsheets/d/149oPuULUnzJYKlzd5cjcxGzmTKzwTvBOrQDWHCBOpVc/edit?usp=sharing)

## 4. Evidencias de pruebas automatizadas

El libro tiene 7 hojas: `Resumen` (tests y resultado por suite, con el reporte y el comando de
ejecución) y las 6 hojas de resultados: `Frontend web (Vitest)`, `Frontend móvil (jest-expo)`,
`Backend seguridad`, `Backend funcional`, `Backend contrato API` y `Backend integración`. Cada fila
declara el test, su trazabilidad a RF y HU/CA, el resultado y una tarjeta de evidencia.

Además de la ejecución manual, el repositorio mantiene una suite automatizada que corre completa
antes de cada entrega:

| Suite | Tests | Comando |
|---|---|---|
| Backend — servicios de dominio | 95 | `mvn test` |
| Backend — seguridad y autorización | 57 | `mvn test` |
| Backend — contrato de API | 9 | `mvn test` |
| Backend — carga de contexto Spring | 1 | `mvn test` |
| Frontend web (Vitest) | 43 | `npm run test` |
| Frontend móvil (jest-expo) | 25 | `npm run test` |
| **Total** | **230** | |

Los tests automatizados usan un espacio de nombres propio (`BE-*`, `FEW-*`, `FEM-*`) y **evidencian**
los casos de negocio; no los reemplazan. Los casos de negocio —incluidos los E2E de Selenium, que
usan IDs `TC-*`— están en la planilla de la sección 2.

Reportes de la corrida:

| Suite | Reporte |
|---|---|
| Frontend web | `Frontend/al_lado-app/test-results/junit.xml` |
| Frontend móvil | `Frontend/al-lado-mobile/test-results/junit.xml` |
| Backend (4 suites) | `Backend/target/surefire-reports/` |

Los reportes los escribe el runner al correr cada suite; no están versionados (el `.gitignore`
excluye `target/`).

[Link](https://docs.google.com/spreadsheets/d/1tX4DbshklfdWaZH1mMSkKUrsJaatEiMuCLKow1I560Y/edit?usp=sharing)

## Convenciones

- **IDs de caso:** `TC-<MÓDULO>-<NNN>` (por ejemplo `TC-POS-004`). El plan es la fuente normativa.
- **Estados:** `PASS`, `FAIL`, `BLOCKED`, `N/A`. Un caso bloqueado no cuenta como aprobado.
- **IDs de Issue:** cada issue del tablero se cita con su número de GitHub y su ID local, por
  ejemplo `AL-FUNC-002 (#72)`.
- **Renumeraciones:** los cambios de identificador se documentan en la hoja `Mapa de IDs`.
