# Roles Principales del Sistema

1. **El Empleador (Vecino con una necesidad):** No es solo un espectador; es un motor de oportunidades. Puede navegar por un catálogo de profesionales cercanos o publicar ofertas específicas para recibir propuestas.
    
2. **El Trabajador (Profesional de la zona):** Tiene una vitrina digital para exponer sus habilidades. Puede recibir ofertas directas basadas en su reputación o buscar activamente tareas que se ajusten a su perfil y ubicación.

3. **Administrador:** Actor técnico interno encargado del mantenimiento operativo de la plataforma, la actualización de taxonomías y la gestión del panel de reportes de seguridad para ejecutar suspensiones o moderación de datos.

---
# Historias de Usuario

## HU-01 <a name="hu-01"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Empleador |
| **Quiero** | Publicar ofertas de trabajo indicando la necesidad del hogar |
| **Para** | Conseguir profesionales cercanos que ayuden a solucionar los problemas rápidamente |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Publicación exitosa de tarea | El Empleador se encuentra autenticado en el sistema y abre el formulario de creación | Completa la descripción, selecciona las etiquetas de especialidad y presiona 'Confirmar Publicación' | El sistema almacena el objeto `CreateTareaDTO` en la base de datos en menos de 1 segundo e indexa la tarea en el mapa. |
| **CA-02** | Control de límites comerciales | El Empleador posee una cuenta en "Nivel Básico" y ya completó las 3 ofertas mensuales | Intenta presionar el botón para confirmar una nueva publicación de trabajo | El sistema bloquea el almacenamiento de datos y despliega un mensaje modal invitándolo a actualizar al "Nivel Pro". |

## HU-02 <a name="hu-02"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Trabajador |
| **Quiero** | Postularme y aceptar solicitudes de tareas activas en mi barrio |
| **Para** | Obtener remuneración y construir una reputación dentro de mi comunidad |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Envío de postulación directa | El Trabajador visualiza una necesidad de un Empleador compatible con su ubicación | Completa el formulario de propuesta económica `PostulacionDTO` y presiona 'Enviar Postulación' | El sistema vincula su postulación a la tarea y actualiza instantáneamente el panel de control del Empleador. |
| **CA-02** | Restricción de prioridad de postulación | Una nueva tarea barrial acaba de ser indexada en el sistema | Un Trabajador con cuenta en "Nivel Básico" intenta postularse dentro de los primeros 15 minutos de vigencia | El sistema bloquea la acción e indica que la oferta está en fase de exclusividad temporal para usuarios "Pro". |

## HU-03 <a name="hu-03"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Empleador |
| **Quiero** | Visualizar perfiles detallados de los trabajadores postulados |
| **Para** | Evaluar sus habilidades y seleccionar al profesional idóneo para el trabajo |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Despliegue de información de confianza | El Empleador se encuentra revisando la lista de postulantes asignada a su necesidad | Selecciona y hace clic sobre el nombre de uno de los Trabajadores postulados | El sistema recupera el objeto `PerfilTrabajadorDTO` y renderiza de forma pública la fotografía, biografía, certificados y su nivel de recomendación. |

## HU-04 <a name="hu-04"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Trabajador |
| **Quiero** | Registrarme en la plataforma y validar mi número de teléfono |
| **Para** | Generar confianza en los clientes potenciales de la zona y habilitar mi contacto directo |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Validación de formatos obligatorios | Un visitante completa el formulario web para crear una cuenta | Ingresa una contraseña de menos de 8 caracteres o introduce un correo electrónico con formato inválido | El sistema bloquea el envío, resalta los campos erróneos y muestra alertas de validación en tiempo real. |
| **CA-02** | Autenticación obligatoria por SMS | El visitante completa correctamente todos los campos obligatorios del `UserRegistrationDTO` | Presiona el botón 'Confirmar Registro' | El sistema envía un token numérico vía SMS en menos de 60 segundos, manteniendo la cuenta inactiva hasta su verificación. |

## HU-05 <a name="hu-05"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Trabajador |
| **Quiero** | Visualizar el perfil del empleador que publicó una necesidad |
| **Para** | Conocer su historial de tareas vecinales y asegurar que es una oferta legítima antes de postularme |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Visualización segura de datos del Empleador | El Trabajador se encuentra revisando las solicitudes de mano de obra disponibles en su zona | Accede a la ficha del Empleador que generó la oferta laboral | El sistema despliega el historial paginado de tareas pasadas y sus preferencias de contratación, ocultando sus datos privados de contacto. |

## HU-06 <a name="hu-06"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Empleador |
| **Quiero** | Calificar con estrellas y dejar una reseña escrita sobre el servicio recibido |
| **Para** | Reportar el desempeño del profesional y ayudar a construir reputación y confianza vecinal |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Consolidación obligatoria del feedback | El Trabajador marcó la tarea como finalizada en el sistema | Completa el formulario de `ValoracionDTO` con estrellas (1-5) y una reseña escrita, y presiona 'Enviar' | El sistema almacena el feedback de forma inmutable, cierra el contrato y recalcula el nivel de recomendación pública del Trabajador. |
| **CA-02** | Propuesta voluntaria de donación | El Empleador ha completado satisfactoriamente el envío de la calificación del servicio | La ventana modal de valoraciones se cierra de forma exitosa | El sistema despliega una interfaz modal para realizar una micro-donación voluntaria (Tip de Gratitud) destinada al servidor. |

## HU-07 <a name="hu-07"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Empleador |
| **Quiero** | Utilizar filtros avanzados de búsqueda basados en especialidades y recomendación |
| **Para** | Encontrar de forma exacta al profesional que se ajuste a los requerimientos de mi avería |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Búsqueda indexada eficiente | El Empleador accede al mapa o motor de búsqueda de la plataforma | Selecciona una etiqueta del catálogo cerrado (ej. Electricidad) y un nivel de estrellas mínimo | El sistema procesa los filtros en el backend y devuelve los profesionales que coinciden en un tiempo inferior a 500 ms. |

## HU-08 <a name="hu-08"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Empleador |
| **Quiero** | Consultar mi historial de contratos y trabajos pasados |
| **Para** | Verificar los detalles de las soluciones contratadas y los profesionales que asistieron a mi hogar |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Integridad del historial de contratos | El Empleador ingresa a su panel de control privado | Hace clic sobre la sección de "Historial de Contratos" | El sistema renderiza un reporte cronológico inalterable con el ID, nombre del Trabajador, fechas y estados de cada servicio. |

## HU-09 <a name="hu-09"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Trabajador |
| **Quiero** | Recibir notificaciones push o alertas automatizadas basadas en mis etiquetas |
| **Para** | Enterarme al instante cuando alguien publique una necesidad compatible con mis habilidades y zona |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Envío inmediato automatizado | Un Empleador consolida la publicación de una solicitud de mano de obra barrial | El motor del backend detecta que las etiquetas y geolocalización de la tarea coinciden con el perfil de un Trabajador | Despacha automáticamente una alerta push o un mensaje integrado a la API de WhatsApp en menos de 30 segundos. |

## HU-10 <a name="hu-10"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Trabajador |
| **Quiero** | Configurar mis días de descanso y mis rangos horarios de servicio |
| **Para** | Evitar que los vecinos me contacten o visualicen mi perfil activo cuando no estoy disponible |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Exclusión del motor de búsquedas | El Trabajador se encuentra en su panel de configuración horaria | Desmarca un bloque de horas o un día específico de la semana como 'No Disponible' y guarda | El backend omite de forma automatizada su perfil de los resultados de búsqueda activos para ese lapso de tiempo. |

## HU-11 <a name="hu-11"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Empleador |
| **Quiero** | Almacenar perfiles de trabajadores seleccionados en una sección de favoritos |
| **Para** | Agilizar su localización y contratarlos directamente ante futuras emergencias |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Marcado e indexación instantánea | El Empleador se encuentra visualizando la vitrina pública de un profesional | Presiona el ícono marcador de "Favorito" | El sistema inserta la relación en la tabla intermedia de la base de datos y añade el acceso directo al panel del Empleador. |

## HU-12 <a name="hu-12"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Trabajador |
| **Quiero** | Visualizar estadísticas de ingresos estimados y trabajos realizados en mi panel de control |
| **Para** | Controlar el rendimiento de mi actividad económica mensual dentro de la plataforma |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Sincronización gráfica de métricas | El Trabajador abre su panel de administración | El frontend consume el endpoint y mapea los atributos del objeto `EstadisticasDTO` | El sistema despliega gráficos cuyos totales coinciden de forma exacta con la suma de sus transacciones laborales completadas. |
| **CA-02** | Restricción de analíticas avanzadas | El Trabajador posee una cuenta gratuita en "Nivel Básico" | Intenta hacer clic en las pestañas de métricas avanzadas de visitas al perfil | El sistema restringe el acceso visual mostrando un candado informativo y un botón de actualización hacia el "Nivel Pro". |

## HU-13 <a name="hu-13"></a>

| Componente | Detalle |
| :---- | :---- |
| **Como** | Usuario (Cualquiera) |
| **Quiero** | Disponer de un botón para reportar perfiles abusivos y participar en foros vecinales |
| **Para** | Mantener la seguridad de la red y compartir experiencias de soporte comunitario en el barrio |

### Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Envío y flujo de reporte preventivo | Un Empleador o Trabajador autenticado detecta un fraude o acoso en la plataforma | Presiona el botón "Reportar", selecciona el motivo, añade evidencia y confirma el envío | El sistema persiste la denuncia en estado `PENDIENTE` y genera una alerta en la interfaz del Administrador para su moderación. |
| **CA-02** | Restricción de alcance geográfico del foro | Un usuario ingresa al foro de soporte e interacción vecinal | Intenta leer o escribir mensajes en los hilos de discusión del foro | El sistema valida automáticamente su ubicación de registro, permitiéndole interactuar solo en el foro asignado a su mismo sector barrial. |

# Requerimientos Funcionales - Al_lado


## RF-01 | Registro de Usuarios

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-01 |
| **Nombre** | Registro de Usuarios |
| **Descripción** | El sistema **debe permitir** a los visitantes crear una cuenta en la plataforma seleccionando el rol de Trabajador o Empleador mediante un formulario web que valide campos obligatorios: nombre completo, correo electrónico, número de teléfono celular y una contraseña. |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Visitante / Formulario de Registro (`UserRegistrationDTO`) |
| **Restricciones de Datos** | • Correo electrónico: Debe cumplir con la estructura estándar (ejemplo@dominio.com).<br>• Teléfono: Formato numérico según código de país.<br>• Contraseña: Mínimo 8 caracteres, incluyendo al menos 1 letra mayúscula, 1 número y 1 carácter especial. |
| **Criterio de Verificación** | Envío automatizado de un SMS o token de validación al número telefónico ingresado en un tiempo menor a 60 segundos. El registro no se consolidará en la base de datos hasta que el token sea verificado. |

## RF-02 | Perfil del Trabajador

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-02 |
| **Nombre** | Perfil del Trabajador |
| **Descripción** | El sistema **debe permitir** al usuario con rol Trabajador configurar su vitrina digital, ingresando su portafolio de trabajos anteriores, descripción de habilidades, selección de zona de cobertura geográfica y la carga de certificados de profesionalidad. |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Trabajador / Formulario de Perfil (`PerfilTrabajadorDTO`) / UC2 |
| **Criterio de Verificación** | El sistema debe guardar el perfil y renderizar en la interfaz pública los botones de contacto directo enlazados a la API de WhatsApp y marcado telefónico tradicional. |

## RF-03 | Perfil del Empleador

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-03 |
| **Nombre** | Perfil del Empleador |
| **Descripción** | El sistema **debe compilar y mostrar** la información de perfil del usuario Empleador, incluyendo de forma obligatoria el historial público de tareas que ha publicado en la comunidad y sus preferencias generales de contratación. |
| **Prioridad** | Media (Should Have) |
| **Actor / Fuente** | Empleador / Panel de Perfil |
| **Criterio de Verificación** | Comprobación de que la consulta a la base de datos recupera y renderiza correctamente la lista de tareas del empleador sin comprometer sus datos privados de contacto inicial. |

## RF-04 | Solicitud de Mano de Obra (Postulación Inversa)

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-04 |
| **Nombre** | Solicitud de Mano de Obra (Postulación Inversa) |
| **Descripción** | El sistema **debe permitir** a un Empleador autenticado publicar una necesidad puntual o avería en el barrio, especificando una descripción del problema, etiquetas de la especialidad requerida y coordenadas geográficas. |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Empleador / Formulario de Tarea (`CreateTareaDTO`) / UC1 / Diagrama de Actividad |
| **Criterio de Verificación** | Al confirmar la publicación, el sistema almacena la tarea en la base de datos en menos de 1 segundo e identifica en tiempo real a los trabajadores cuyas etiquetas de especialidad coincidan con la demanda para lanzar las alertas push/WA en un tiempo menor a 30 segundos. |

## RF-05 | Sistema de Valoraciones y Reseñas

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-05 |
| **Nombre** | Sistema de Valoraciones y Reseñas |
| **Descripción** | El sistema **debe permitir** al Empleador calificar un trabajo marcado como completado por parte del consumidor final, requiriendo de forma obligatoria una asignación de estrellas y una reseña escrita para construir la jerarquía de confianza vecinal. |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Empleador / Formulario de Feedback (`ValoracionDTO`) / UC5 / Diagrama de Secuencia |
| **Criterio de Verificación** | Al guardar la reseña, el sistema debe ejecutar una tarea asíncrona que recalcule el "nivel de recomendación" general del trabajador e impacte su perfil en tiempo real, permitiendo además filtros de búsqueda basados en dicha métrica. |

## RF-06 | Categorización por Especialidad

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-06 |
| **Nombre** | Categorización por Especialidad |
| **Descripción** | El sistema **debe proveer y mantener** un catálogo cerrado y estandarizado de etiquetas de especialidad (ej. Electricidad, Cuidado de personas, Programación) para indexar de manera unívoca los perfiles y las demandas. |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Sistema / Base de Datos / UC1 / UC3 |
| **Criterio de Verificación** | Los filtros de búsqueda del frontend deben realizar la indexación utilizando exclusivamente este catálogo, retornando los resultados correspondientes en menos de 500 milisegundos. |

## RF-07 | Favoritos

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-07 |
| **Nombre** | Favoritos |
| **Descripción** | El sistema **debe permitir** a los Empleadores guardar perfiles de trabajadores específicos en una lista personalizada para facilitar accesos directos y contrataciones rápidas en el futuro. |
| **Prioridad** | Baja (Could Have) |
| **Actor / Fuente** | Empleador / Interfaz de Usuario / UC6 |
| **Criterio de Verificación** | Al presionar el ícono de marcador en el perfil del trabajador, este debe aparecer listado instantáneamente en la sección correspondiente del panel del empleador. |

## RF-08 | Historial de Contratos

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-08 |
| **Nombre** | Historial de Contratos |
| **Descripción** | El sistema **debe registrar de forma inmutable** cada interacción contractual, guardando los identificadores de los participantes, fechas críticas, etiquetas del servicio y el estado de la transacción para el seguimiento de la actividad económica y social. |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Sistema AlLado / Persistencia de Datos / UC1 / Diagrama de Secuencia |
| **Criterio de Verificación** | Comprobación mediante auditoría directa en la base de datos de que cada ciclo de trabajo cerrado genera de forma exitosa una entrada inalterable asociada al ID de ambos usuarios. |

## RF-09 | Panel de Estadísticas

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-09 |
| **Nombre** | Panel de Estadísticas |
| **Descripción** | El sistema **debe calcular y desplegar** visualizaciones gráficas de datos de rendimiento diferenciados: métricas para el usuario (trabajos completados, ingresos mensuales acumulados) y para la administración (categorías más demandadas en el barrio). |
| **Prioridad** | Media (Should Have) |
| **Actor / Fuente** | Trabajador / Administrador / Dashboard Técnico (`EstadisticasDTO`) / UC9 |
| **Criterio de Verificación** | Los datos numéricos expuestos en el frontend deben coincidir exactamente con las funciones de agregación (`SUM`, `COUNT`) ejecutadas sobre la base de datos de contratos. |

## RF-10 | Panel de Reportes

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-10 |
| **Nombre** | Panel de Reportes |
| **Descripción** | El sistema **debe proveer** un módulo de seguridad para que cualquier usuario autenticado reporte comportamientos inapropiados o incumplimientos, almacenando la alerta en la base de datos para auditoría y moderación. |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Usuario General / Administrador / Módulo de Denuncias / UC8 y UC12 |
| **Criterio de Verificación** | El envío de una denuncia debe crear un registro con estado `PENDIENTE` en el panel de moderación, habilitando al administrador la ejecución de acciones correctivas o bloqueos de cuenta. |

## RF-11 | Integración con redes sociales

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-11 |
| **Nombre** | Integración con redes sociales |
| **Descripción** | El sistema **debe proveer** botones de acceso directo dinámicos para que los Trabajadores puedan compartir el hipervínculo de su perfil público o sus reseñas recibidas en plataformas externas como Facebook e Instagram para ganar más visibilidad. |
| **Prioridad** | Baja (Could Have) |
| **Actor / Fuente** | Trabajador / API de Compartido Externo |
| **Criterio de Verificación** | Inclusión correcta de etiquetas Open Graph (`og:title`, `og:description`) en la cabecera HTML para asegurar un despliegue visual estético al compartirse externamente. |

## RF-12 | Notificaciones Personalizadas

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-12 |
| **Nombre** | Notificaciones Personalizadas |
| **Descripción** | El sistema **debe despachar** alertas automáticas a los usuarios basadas estrictamente en las preferencias de configuración individuales introducidas por el usuario (ejemplo: “avisarme solo de trabajos de electricidad en mi zona”). |
| **Prioridad** | Alta (Must Have) |
| **Actor / Fuente** | Sistema AlLado / Panel de Preferencias / UC4 |
| **Criterio de Verificación** | Despacho automatizado de notificaciones push o mensajes integrados en un tiempo menor a 30 segundos tras la creación del evento que dispare la condición configurada. |

## RF-13 | Soporte Comunitario

| Atributo | Detalle Técnico |
| :--- | :--- |
| **Identificador** | RF-13 |
| **Nombre** | Soporte Comunitario |
| **Descripción** | El sistema **debe habilitar** foros o espacios centralizados de interacción vecinal donde los usuarios validados puedan publicar recomendaciones, dar consejos o compartir experiencias abiertas dentro de la red. |
| **Prioridad** | Baja (Could Have) |
| **Actor / Fuente** | Empleador / Trabajador / Módulo de Comunidad |
| **Criterio de Verificación** | El sistema debe asociar cada entrada al área geográfica del usuario y renderizar los hilos de conversación de manera exclusiva para los vecinos pertenecientes a esa misma zona. |

# Modelo de Negocio

## A. Estrategia Freemium

- **Nivel Básico (Gratis):** Acceso al mapa de profesionales, publicación de hasta 3 ofertas mensuales y perfil con portafolio estándar.
    
- **Nivel Pro (Suscripción Mensual):** * **Para el Trabajador:** Posicionamiento prioritario en las búsquedas (etiqueta "Destacado"), estadísticas de visualización de perfil y posibilidad de postularse a ofertas antes que los usuarios gratuitos.
    
    - **Para el Empleador:** Publicaciones ilimitadas y acceso a verificaciones de identidad de profesionales (Sello de Confianza).
        

## B. Publicidad de Cercanía (Hyper-local Ads)

En lugar de anuncios genéricos, vendemos espacios a comercios del barrio (ferreterías, pinturerías, casas de repuestos).

- **Ejemplo:** Si un usuario busca un "Carpintero", el sistema muestra un banner discreto de una maderera local en la misma zona.
    

## C. Sistema de Donaciones y Crowdfunding

- **Tip de Gratitud:** Al finalizar un trabajo exitoso, se invita al empleador a realizar una pequeña donación para mantener los servidores de la plataforma ("Invita un café al equipo de AlLado").
    
- **Sponsorship:** Alianzas con centros vecinales o municipios interesados en digitalizar la bolsa de empleo local.



# Enlace al Google Drive con la documentación tecnica del proyecto. 

https://drive.google.com/drive/folders/1KohFB2MUOqLzUWI_8c43gPJ-8f51rPej?usp=drive_link
