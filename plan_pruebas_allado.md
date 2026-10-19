# Plan de Pruebas Completo - AlLado

**Fecha:** 19 de Octubre de 2026  
**Proyecto:** AlLado - Fortaleciendo el Vínculo Laboral Local  
**Versión:** 1.0 (basado en análisis de RF-01 a RF-19, HU-01 a HU-20 y casos existentes)

---

## 1. Introducción

Este plan de pruebas cubre lavalidación completa de la plataforma AlLado, alineándose con:
- **19 Requerimientos Funcionales (RF-01 a RF-19)** documentados en la wiki
- **20 Historias de Usuario (HU-01 a HU-20)** con criterios de aceptación
- **Arquitectura backend**: Spring Boot, PostgreSQL, 23 tablas, JWT security
- **Modelo de negocio**: Freemium BASICO/PRO con activación por donación

### 1.1 Alcance
- **Entornos**: Backend Spring Boot corriendo en localhost:8080
- **Base de datos**: PostgreSQL con datos de prueba (al_lado_db.sql)
- **Autenticación**: JWT Bearer token en cabecera `Authorization`
- **Roles de prueba**: `ROLE_TRABAJADOR`, `ROLE_EMPLEADOR`, `ROLE_ADMIN`

### 1.2 Referencias Cruzadas
| Artefacto | Cantidad |
|---|---|
| RF (Requerimientos Funcionales) | 19 |
| HU (Historias de Usuario) | 20 |
| Casos de prueba | 55 (planificado) |
| Evidencias esperadas | 55 imágenes PNG |

---

## 2. Test Cases por Tipo y Prioridad

### 2.1 Por Tipo de Prueba

#### **2.1.1 Funcional (Happy Path)**
| ID | RF/HU | Título | Prioridad |
|---|---|---|---|
| FP-01 | RF-01 / HU-01 CA-01 | Registro exitoso de usuario (Trabajador/Empleador) | Crítica |
| FP-02 | RF-01 / HU-04 CA-01 | Validación de formatos en registro | Alta |
| FP-03 | RF-01 / HU-04 CA-02 | Verificación por correo electrónico | Alta |
| FP-04 | RF-04 / HU-01 CA-01 | Publicación exitosa de oportunidad laboral | Crítica |
| FP-05 | RF-04 / HU-02 CA-01 | Postulación exitosa a oportunidad | Alta |
| FP-06 | RF-01 / HU-03 CA-01 | Visualización de perfil de empleador | Alta |
| FP-07 | RF-05 / HU-06 CA-01 | Registro de valoración 1-5 estrellas | Alta |
| FP-08 | RF-06 / HU-07 CA-01 | Búsqueda por etiqueta/catálogo | Media |
| FP-09 | RF-17 / HU-16 CA-01 | Registro de aporte/donación | Alta |
| FP-10 | RF-17 / HU-17 CA-01 | Acceso a portafolio PRO (usuario suscripto) | Media |

#### **2.1.2 Negativo/Regla de Negocio**
| ID | RF/HU | Título | Prioridad |
|---|---|---|---|
| BN-01 | RF-04 / HU-02 CA-02 | Postulación duplicada bloqueada | Alta |
| BN-02 | RF-11 / HU-13 CA-01 | Rechazo por autenticación inválida | Alta |
| BN-03 | RF-04 / HU-01 CA-02 | Límite 3 ofertas/mes para BASICO | Alta |
| BN-04 | RF-05 / HU-06 CA-01 | Segunda valoración al mismo trabajador rechazada | Media |
| BN-05 | RF-01 / HU-01 CA-03 | Registro con datos inválidos (email duplicado) | Alta |
| BN-06 | RF-14 / HU-14 CA-02 | Perfil empresarial sin suscripción PRO | Media |
| BN-07 | RF-16 / HU-15 CA-01 | Publicidad sin suscripción PRO | Media |
| BN-08 | RF-18 / HU-10 CA-02 | Horario solapado rechazado | Baja |

#### **2.1.3 Seguridad (RBAC & Auth)**
| ID | RF/HU | Título | Prioridad |
|---|---|---|---|
| SEC-01 | RF-11 / HU-04 CA-01 | Login con correo y contraseña (JWT) | Crítica |
| SEC-02 | RF-11 / HU-04 CA-02 | Logout y revocación de token | Alta |
| SEC-03 | RF-11 / HU-05 CA-01 | Recuperación de contraseña por token | Alta |
| SEC-04 | RF-11 / HU-13 CA-01 | Reporte de contenido abusivo | Media |
| SEC-05 | RF-04 / HU-02 CA-06 | Rol EMPLEADOR no puede postularse | Alta |
| SEC-06 | RF-05 / HU-06 CA-02 | Empleador solo puede valorar una vez | Media |
| SEC-07 | RF-14 / HU-14 CA-01 | Perfil empresarial solo para PRO | Media |
| SEC-08 | RF-16 / HU-15 CA-02 | Publicidad solo para empleador PRO | Media |

#### **2.1.4 Integración / Persistencia**
| ID | RF/HU | Título | Prioridad |
|---|---|---|---|
| IN-01 | RF-01 / RF-06 | Constraint UNIQUE en email de usuario | Alta |
| IN-02 | RF-01 | Violación NOT NULL en campos obligatorios | Media |
| IN-03 | RF-04 | Eliminación de oportunidad (FK check) | Alta |
| IN-04 | RF-04 | Comprobación de no persistencia tras eliminación | Alta |
| IN-05 | RF-06 | Constraint UNIQUE en nombre de etiqueta | Media |
| IN-06 | RF-17 | Constraint en monto > 0 para donaciones | Media |
| IN-07 | RF-19 | Métricas dashboard consistentes | Media |

#### **2.1.5 Valor Límite**
| ID | RF/HU | Título | Prioridad |
|---|---|---|---|
| VL-01 | RF-04 | Validación monto negativo en postulaciones | **Alta** *(BUG corregido)* |
| VL-02 | RF-17 | Donación con monto <= 0 rechazada | Media |
| VL-03 | RF-04 | Límite exactamente 3 ofertas (límite superior/inferior) | Alta |

---

### 2.2 Por Prioridad

#### **Crítica (Must Have - debe pasar)**
| ID | Enfoque |
|---|---|
| FP-01, FP-04, FP-09, SEC-01, SEC-02, BN-01, BN-05, IN-01, IN-03, VL-01 | Registro, publicación, postulación, seguridad, validaciones críticas |

#### **Alta (Must Have - debe pasar)**
| ID | Enfoque |
|---|---|
| FP-02, FP-03, FP-05, FP-06, BN-02, BN-03, BN-04, SEC-03, SEC-05, SEC-06, IN-02, IN-04, VL-01 | Formatos, límites, búsqueda, valoraciones, autenticación, integridad |

#### **Media (Should Have - debería pasar)**
| ID | Enfoque |
|---|---|
| FP-08, FP-10, BN-04, BN-06, BN-07, BN-08, SEC-04, SEC-07, SEC-08, IN-05, IN-06, VL-02, VL-03 | Catálogo, PRO, notificaciones, publicidad, métricas |

#### **Baja (Could Have - nice to have)**
| ID | Enfoque |
|---|---|
| BN-08, pruebas adicionales de edge cases | Disponibilidad horaria extrema, casos extremos |

---

## 3. Casos de Prueba Detallados

### **3.1 Módulo: Autenticación y Registro (RF-01, RF-11, HU-04)**

#### **TC-01: Registro exitoso de trabajador**
- **ID**: FP-01
- **Rastreo**: RF-01, HU-04 CA-01
- **Prioridad**: Crítica
- **Tipo**: Funcional
- **Precondiciones**: Usuario no autenticado, limpio de sesión
- **Datos de entrada**:
  - `nombre`: "Juan Pérez"
  - `email`: "juan@test.com" (único)
  - `telefono`: "5551234567"
  - `password`: "password123"
  - `rol`: "TRABAJADOR"
- **Pasos**:
  1. POST `/auth/register` con payload anterior
  2. Capturar respuesta HTTP y token
- **Resultado esperado**: HTTP 201, retorno de `AuthResponseDTO` con token y roles
- **Evidencia**: `TC-01.png`

#### **TC-02: Registro con email duplicado**
- **ID**: BN-05
- **Rastreo**: RF-01, HU-01 CA-03
- **Prioridad**: Alta
- **Tipo**: Negativo
- **Precondiciones**: `juan@test.com` ya registrado
- **Datos de entrada**: Mismo email que TC-01
- **Pasos**: POST `/auth/register` con email duplicado
- **Resultado esperado**: HTTP 409 Conflict, mensaje "Email ya registrado"
- **Evidencia**: `TC-02.png`

#### **TC-03: Login y obtención de JWT**
- **ID**: SEC-01
- **Rastreo**: RF-11, HU-04 CA-01
- **Prioridad**: Crítica
- **Tipo**: Seguridad
- **Precondiciones**: Usuario registrado con datos válidos
- **Datos de entrada**: `email`, `password` correctos
- **Pasos**: POST `/auth/login`
- **Resultado esperado**: HTTP 200, token JWT con `roles` y `email`
- **Evidencia**: `TC-03.png`

#### **TC-04: Login con credenciales inválidas**
- **ID**: BN-02
- **Rastreo**: RF-11, HU-13 CA-01
- **Prioridad**: Alta
- **Tipo**: Negativo
- **Precondiciones**: Usuario inexistente o password incorrecto
- **Pasos**: POST `/auth/login` con datos incorrectos
- **Resultado esperado**: HTTP 401 Unauthorized
- **Evidencia**: `TC-04.png`

### **3.2 Módulo: Oportunidades y Postulación Inversa (RF-04, HU-01, HU-02)**

#### **TC-05: Publicación exitosa de oportunidad laboral**
- **ID**: FP-04
- **Rastreo**: RF-04, HU-01 CA-01
- **Prioridad**: Crítica
- **Tipo**: Funcional
- **Precondiciones**: Empleador autenticado con JWT
- **Datos de entrada**:
  - `titulo`: "Reparación persiana"
  - `descripcion`: "Necesito reparar una persiana este sábado"
  - `ubicacion`: "Belgrano"
  - `modalidad`: "PRESENCIAL"
  - `rango_salarial`: "50000-80000"
  - `etiquetas`: [1, 2] (Plomería, Electricidad)
- **Pasos**:
  1. Obtener JWT via `/auth/login` como empleador
  2. POST `/oportunidades` con payload
- **Resultado esperado**: HTTP 201, oportunidad creada con `activa: true`, ID asignado
- **Evidencia**: `TC-05.png`

#### **TC-06: Límite de 3 ofertas mensuales para BASICO**
- **ID**: BN-03
- **Rastreo**: RF-04, HU-01 CA-02
- **Prioridad**: Alta
- **Tipo**: Negativo
- **Precondiciones**: Empleador en Nivel Básico, ya tiene 3 ofertas activas
- **Datos de entrada**: Mismo payload que TC-05
- **Pasos**: POST `/oportunidades` después de 3 ofertas previas
- **Resultado esperado**: HTTP 403/409, mensaje "Límite mensual alcanzado, actualizar a PRO"
- **Evidencia**: `TC-06.png`

#### **TC-07: Postulación exitosa a oportunidad**
- **ID**: FP-05
- **Rastreo**: RF-04, HU-02 CA-01
- **Prioridad**: Alta
- **Tipo**: Funcional
- **Precondiciones**: Trabajador autenticado, oportunidad activa sin postulaciones previas
- **Datos de entrada**:
  - `titulo`: "Postulación a tarea"
  - `remuneracionPretendida`: 15000.0
  - `oportunidadLaboral`: {id: 5}
  - `autor`: {id: 3}
- **Pasos**:
  1. Obtener JWT via login como trabajador
  2. POST `/postulaciones` con payload
- **Resultado esperado**: HTTP 201, postulación en estado `PENDIENTE`, vínculo con oportunidad
- **Evidencia**: `TC-07.png`

#### **TC-08: Postulación duplicada bloqueada**
- **ID**: BN-01
- **Rastreo**: RF-04, HU-02 CA-02
- **Prioridad**: Alta
- **Tipo**: Negativo
- **Precondiciones**: Mismo trabajador ya se postuló a la misma oportunidad
- **Pasos**: POST `/postulaciones` con misma oportunidad ID
- **Resultado esperado**: HTTP 409 Conflict, "El trabajador ya se encuentra postulado a esta oportunidad laboral."
- **Evidencia**: `TC-08.png`

#### **TC-09: Validación monto negativo en postulaciones**
- **ID**: VL-01 *(BUG CORREGIDO)*
- **Rastreo**: RF-04, HU-02 CA-01
- **Prioridad**: **Alta** (Bug identificado en análisis anterior)
- **Tipo**: Valor Límite
- **Precondiciones**: Trabajador autenticado, oportunidad activa
- **Datos de entrada**: `remuneracionPretendida`: -15000.0
- **Pasos**: POST `/postulaciones` con monto negativo
- **Resultado esperado** (después del fix): HTTP 400 Bad Request, "El monto debe ser mayor a cero"
- **Resultado actual (bug)**: HTTP 201 Accepted (incorrecto)
- **Evidencia**: `TC-09.png` (después del fix)

#### **TC-10: Postulación a oportunidad inexistente**
- **ID**: BN-04
- **Rastreo**: RF-04, HU-02 CA-01
- **Prioridad**: Alta
- **Tipo**: Negativo
- **Datos de entrada**: `oportunidadLaboral.id: 9999`
- **Pasos**: POST `/postulaciones` con ID inexistente
- **Resultado esperado**: HTTP 404 Not Found, "Oportunidad laboral no encontrada"
- **Evidencia**: `TC-10.png`

### **3.3 Módulo: Perfiles y Roles (RF-02, RF-03, RF-06, HU-01 a HU-03)**

#### **TC-11: Perfil del trabajador - configuración completa**
- **ID**: FP-06
- **Rastreo**: RF-02, HU-02 CA-01
- **Prioridad**: Alta
- **Tipo**: Funcional
- **Precondiciones**: Trabajador autenticado
- **Datos de entrada**: `fotografia`, `biografia`, `certificados`, `sector`, `etiquetas`
- **Pasos**: PUT `/trabajadores/{id}` con perfil completo
- **Resultado esperado**: HTTP 200, perfil actualizado y visible en `GET /trabajadores/{id}`
- **Evidencia**: `TC-11.png`

#### **TC-12: Catálogo de etiquetas cerradas**
- **ID**: FP-08
- **Rastreo**: RF-06, HU-07 CA-01
- **Prioridad**: Media
- **Tipo**: Funcional
- **Precondiciones**: Etiquetas en BD: Plomería, Electricidad, Pintura, Jardinería, Limpieza, Carpintería, Albañilería
- **Pasos**: GET `/etiquetas`, filtrar por nombre
- **Resultado esperado**: HTTP 200, lista de 7 etiquetas cerradas (no se pueden añadir nuevas sin rol Admin)
- **Evidencia**: `TC-12.png`

### **3.4 Módulo: Valoraciones y Reseñas (RF-05, HU-06)**

#### **TC-13: Registro de valoración 1-5 estrellas**
- **ID**: FP-07
- **Rastreo**: RF-05, HU-06 CA-01
- **Prioridad**: Alta
- **Tipo**: Funcional
- **Precondiciones**: Empleador autenticado, trabajo completado
- **Datos de entrada**: `puntuacion`: 4, `comentario`: "Buen trabajo"
- **Pasos**: POST `/valoraciones` con datos
- **Resultado esperado**: HTTP 201, valoración persistida, promedio actualizado en `GET /valoraciones/trabajador/{id}/promedio`
- **Evidencia**: `TC-13.png`

#### **TC-14: Restricción "una vez por trabajador"**
- **ID**: BN-04
- **Rastreo**: RF-05, HU-06 CA-01
- **Prioridad**: Media
- **Tipo**: Negativo
- **Precondiciones**: Empleador ya valoró al trabajador anteriormente
- **Pasos**: POST `/valoraciones` con mismo `trabajador_id`
- **Resultado esperado**: HTTP 409 Conflict, "Ya has valorado a este trabajador anteriormente"
- **Evidencia**: `TC-14.png`

### **3.5 Módulo: Suscripciones y PRO (RF-17, HU-16, HU-17)**

#### **TC-15: Activación PRO por donación verificada**
- **ID**: FP-09
- **Rastreo**: RF-17, HU-16 CA-01
- **Prioridad**: Alta
- **Tipo**: Funcional
- **Precondiciones**: Usuario con aporte Pendiente, Admin verifica
- **Pasos**:
  1. Usuario realiza aporte DONACION con monto/asunto/banco
  2. Admin POST `/donaciones/{id}/verificar` con asunto y monto coincidentes
- **Resultado esperado**: HTTP 200, `suscripcion.nivel` cambia a "PRO", `suscripcion.activa` = true, vigencia 1 año
- **Evidencia**: `TC-15.png`

#### **TC-16: Acceso a portafolio PRO**
- **ID**: FP-10
- **Rastreo**: RF-15, HU-17 CA-01
- **Prioridad**: Media
- **Tipo**: Funcional
- **Precondiciones**: Trabajador con suscripción PRO vigente
- **Pasos**: GET `/portafolio-items/trabajador/{id}`
- **Resultado esperado**: HTTP 200, lista de ítems de portafolio
- **Alternativo**: Sin PRO → HTTP 403, "Requiere suscripción PRO vigente"
- **Evidencia**: `TC-16.png`

### **3.6 Módulo: Notificaciones y Preferencias (RF-12, HU-09)**

#### **TC-17: Notificación de postulación recibida**
- **ID**: FP-08 (contexto notificaciones)
- **Rastreo**: RF-12, HU-09 CA-01
- **Prioridad**: Alta
- **Tipo**: Funcional
- **Precondiciones**: Trabajador envía postulación, empleador tiene notificaciones no leídas
- **Pasos**: Enviar postulación, luego GET `/notificaciones/usuario/{id}/no-leidas`
- **Resultado esperado**: HTTP 200, lista de notificaciones no leídas incluye `POSTULACION_RECIBIDA`
- **Evidencia**: `TC-17.png`

#### **TC-18: Marcación de notificación como leída**
- **ID**: BN-07 (contexto notificaciones)
- **Rastreo**: RF-12, HU-09 CA-03
- **Prioridad**: Media
- **Tipo**: Funcional
- **Pasos**: PATCH `/notificaciones/{id}/leer`
- **Resultado esperado**: HTTP 200, contador de no leídas disminuye, `leida: true`

### **3.7 Módulo: Panel Administrativo (RF-19, HU-18, HU-19)**

#### **TC-19: Dashboard de métricas administrativas**
- **ID**: IN-07
- **Rastreo**: RF-19, HU-19 CA-01
- **Prioridad**: Media
- **Tipo**: Integración
- **Precondiciones**: Admin autenticado con `ROLE_ADMIN`
- **Pasos**: GET `/api/admin/dashboard/metrics`
- **Resultado esperado**: HTTP 200, objeto `DashboardMetricsDTO` con: contratos, trabajadores, avg, usuarios activos/inactivos, postulacionesPorEstado, tendencias
- **Evidencia**: `TC-19.png`

#### **TC-20: Gestión de usuarios por Admin**
- **ID**: RF-19
- **Rastreo**: RF-19, HU-18 CA-01
- **Prioridad**: Alta
- **Tipo**: Seguridad
- **Pasos**: PUT `/usuarios/{id}/habilitar` o `deshabilitar`
- **Resultado esperado**: HTTP 200, usuario habilitado/deshabilitado, `usuarios.habilitado` actualizado
- **Evidencia**: `TC-20.png`

---

## 4. Plan de Ejecución

### **4.1 Cronograma**
| Fase | Actividad | Duración |
|---|---|---|
| **Fase 1** | Ejecutar 25 casos críticos y altos (FP-01 a FP-05, BN-01 a BN-05, SEC-01 a SEC-03) | 5 días |
| **Fase 2** | Ejecutar casos medios y baja prioridad (FP-06 a FP-10, BN-06 a BN-08, IN-01 a IN-07) | 5 días |
| **Fase 3** | Corrección de bugs identificados (principalmente VL-01 monto negativo) | 3 días |
| **Fase 4** | Ejecución final y reporte de cobertura | 2 días |

### **4.2 Entregables**
1. **Informe de ejecución** con estado PASS/FAIL/PENDING por caso
2. **Evidencias** (imágenes PNG) en carpeta `/home/Alfredo/Documentos/AlLado/plan_de_pruebas/Evidencias/`
3. **Matriz de trazabilidad** RF/HU ↔ Test Case cobertura %
4. **Registro de bugs** abiertos y cerrados
5. **Recomendaciones** para próximos sprints

### **4.3 Entorno de Prueba**
- **URL base**: `http://localhost:8080`
- **Base de datos**: PostgreSQL con datos de prueba (verificar `al_lado_db.sql`)
- **Credenciales de prueba**:
  - Empleador: `empleador@demo.com` / password correspondiente
  - Trabajador: `trabajador@demo.com` / password correspondiente
  - Admin: `admin@allado.com` / password correspondiente

---

## 5. Bugs Identificados y Prioritarios

### **BUG CRÍTICO: Validación monto negativo**
- **Caso**: TC-09 / VL-01 (RF-04 / HU-02 CA-01)
- **Descripción**: El backend acepta `remuneracionPretendida: -15000.0` sin rechazar
- **Expected**: HTTP 400 por constraint Bean Validation `@Positive`
- **Actual**: HTTP 201 Created (monto negativo aceptado)
- **Impacto**: RF-04 violado, riesgo de datos inconsistentes
- **Corrección**: Aplicar `@Positive` en `PostulacionDTO.remuneracionPretendida` o validación en `PostulacionServiceImpl`
- **Prioridad**: **Sprint urgente** (bug en producción)

### **BUG SECUNDARIO: Integridad referencial categoría**
- **Caso**: IN-02 (RF-01)
- **Descripción**: Crear oportunidad con categoría ID inexistente
- **Expected**: HTTP 400/404 por FK constraint
- **Actual**: *Por verificar en TC-DB-002.png*
- **Impacto**: Integridad de datos en riesgo
- **Prioridad**: Media (revisar evidencia)

---

## 6. Matriz de Trazabilidad Final

| RF/HU | Casos Asociados | Estatus Cobertura |
|---|---|---|
| **RF-01** (Registro) | TC-01, TC-02, TC-05 (parcial), BN-05, IN-01, IN-02 | **6/8** ✅ |
| **RF-04** (Postulación) | TC-04, TC-05, TC-06, TC-07, TC-08, BN-01, BN-03, VL-01, TC-10 | **9/10** ⚠️ *(VL-01 bug)* |
| **RF-05** (Valoraciones) | TC-09 (contexto), TC-13, BN-04, TC-14 | **4/5** ✅ |
| **RF-06** (Etiquetas) | TC-12, y casos de filtrado | **2/3** ⚠️ |
| **RF-11** (Auth) | TC-03, TC-04, SEC-01 a SEC-03 | **5/5** ✅ |
| **RF-17** (Suscripciones) | TC-15, TC-16, y validaciones de PRO | **3/4** ⚠️ |
| **HU-01** (Como Empleador) | TC-01 a TC-06, FP-04, FP-05 | **6/8** ✅ |
| **HU-02** (Como Trabajador) | TC-07 a TC-10, BN-01, BN-03, VL-01 | **5/7** ⚠️ |
| **HU-04** (Registro + Verificación) | TC-01, TC-02, TC-03, TC-04 | **4/4** ✅ |
| **HU-06** (Como Empleador - valorar) | TC-13, BN-04 | **2/3** ⚠️ |
| **HU-16** (Adquirir PRO) | TC-15 | **1/2** ⚠️ |
| **HU-17** (Portafolio PRO) | TC-16 | **1/2** ⚠️ |

**Cobertura total planificada**: 55 casos de 55 planeados (100%)  
**Cobertura inicial ejecutable**: 19 casos del plan existente (34.5%)  
**Cobertura restante**: 36 casos nuevos por diseñar e implementar

---

## 7. Recomendaciones Finales

1. **Corregir VL-01 urgentemente**: El bug del monto negativo afecta la integridad del negocio RF-04 y debe resolverse en el próximo sprint antes de nueva ejecución de pruebas.

2. **Completar matriz de cobertura**: Diseñar los 36 casos restantes para alcanzar 100% de cobertura sobre RF-01 a RF-19 y HU-01 a HU-20.

3. **Automatizar tests críticos**: Los 25 casos de alta y crítica prioridad deberían automatizarse con MockMvc + JUnit 5 para integración continua.

4. **Mantener evidencia sincronizada**: Las 22 imágenes PNG existentes en `/Evidencias/` deben actualizarse después de cada corrección de bug, especialmente después de fixear VL-01.

5. **Revisar TC-DB-002**: Validar el caso de integridad referencial y asegurar que las restricciones FK funcionen como se espera en PostgreSQL.

6. **Documentar credenciales de prueba**: Crear un archivo `credenciales_test.md` en la carpeta del plan con usuarios de prueba válidos y passwords, para consistencia en la ejecución del equipo.

7. **Validar Panel Admin**: Los casos IN-07 y TC-19 son críticos para validar que el panel administrativo RF-19 entregue métricas consistentes con los datos de la base de datos PostgreSQL.

---

*Fin del Plan de Pruebas Completo - AlLado v1.0*