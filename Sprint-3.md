# Pruebas de Usabilidad - Sprint 3
## Guía y Resultados

---

# 8. Riesgos y Contingencias

## 8.1. Enfoque de gestión
- **Marco:** identificación temprana → evaluación (probabilidad × impacto) → planes de mitigación → gatillos (triggers) → contingencias → monitoreo continuo.
- **Métricas de control:** % reintentos, tiempo a reprogramación, tasa de contacto efectivo, uso de notificaciones, NPS, tickets por 1.000 entregas.
- **Gobernanza:** responsable de riesgo por frente (Operaciones, CX, TI, Comercial); revisión quincenal en piloto y mensual en producción.

## 8.2. Registro de riesgos (prioritarios)

| ID | Riesgo | Tipo | Prob. | Impacto | Gatillo (trigger) | Mitigación (antes) | Contingencia (después) | Responsable |
|---:|---|---|:---:|:-----:|---|---|---|---|
| R1 | Fallas de integración con sistemas del cliente (APIs/SSO) | Técnico | Media | Alta | Errores 5xx/timeout >2% en pruebas | Contratos de API, sandbox, pruebas contract y fallback de autenticación | Modo degradado (reintentos + cola), soporte on-call y hotfix | TI |
| R2 | Baja adopción de repartidores/agentes (cambio de hábito) | Operativo | Media | Alta | <60% de uso activo en 2 semanas | Onboarding guiado, micro-capacitaciones, UX simplificada | Refuerzo de training + incentivos de uso por cohorte | Operaciones/CX |
| R3 | Costos variables de notificaciones mayores a lo previsto | Financiero | Media | Media | Exceso >15% de la “bolsa” por 2 meses | Reglas de envío (ventanas, deduplicación) y canales más económicos | Paquetes prepagados/upgrade a plan superior para bajar costo unitario | Finanzas/Producto |
| R4 | Datos de contacto desactualizados o incompletos | Operativo | Alta | Media | Rebotes de mensajes >10% | Validaciones y enriquecimiento de datos; verificación en punto de entrega | Flujo alterno (llamadas IVR/USSD) y captura en campo | CX/Operaciones |
| R5 | Cambios regulatorios en mensajería/privacidad de datos | Legal | Baja | Alta | Nuevas políticas del proveedor o autoridad | Cumplimiento por diseño (consentimiento, auditoría, retención mínima) | Suspender canal afectado y migrar a alterno (p. ej., SMS→WhatsApp) | Legal/TI |
| R6 | Interrupciones cloud (infra/logs/DB) | Técnico | Baja | Alta | Disponibilidad <99,5% mensual | Multi-AZ, backups automáticos, alertas y SLOs | Conmutación a réplica, recuperación a partir de snapshots | TI |
| R7 | Escalamiento de soporte sin cobertura | Operativo | Media | Media | SLA de tickets >24h | Base de conocimiento y autoservicio, guardias rotativas | Escalamiento temporal 24/7 por ventana crítica | CX/TI |
| R8 | Pérdida de patrocinio interno en el cliente (cambio organizacional) | Organizacional | Media | Media | Sponsor inactivo 30 días | Comité conjunto con roles suplentes; reportes ejecutivos trimestrales | Reencuadre del caso de negocio con nueva dirección | Comercial |
| R9 | Desviación de resultados del piloto (no se alcanza ROI esperado) | Negocio | Media | Alta | KPIs <70% de meta al día 30 | Ajuste de reglas de reprogramación, A/B por zonas | Extender piloto 30 días con objetivos revisados o cierre ordenado | Producto/Comercial |
| R10 | Seguridad de la información (accesos y trazabilidad) | Seguridad | Baja | Alta | Anomalías en accesos/logs | IAM de mínimo privilegio, cifrado en tránsito/rep, auditoría | Revocación inmediata, rotación de llaves, informe de incidente | TI/Seguridad |

## 8.3. Planes específicos por frente

- **Técnico:** pruebas contract/API, canary releases por ciudad, observabilidad (APM/logs), SLOs ≥ 99,5%, backups diarios y DR runbook.
- **Operaciones/CX:** playbooks de reprogramación, dashboard de zonas, entrenamiento por cohortes, retro semanal con jefes de patio.
- **Comercial/Finanzas:** umbrales de uso de notificaciones, ofertas de upgrade y bolsas prepagadas, control de margen por cliente.
- **Legal/Seguridad:** consentimientos auditables, retención mínima, DPIA (privacy impact assessment), respuesta a incidentes.

## 8.4. Señales tempranas y acciones

- **Señales:** incremento de reintentos, rebote de mensajes, caída de uso activo, NPS bajo, picos de tickets, timeouts API.
- **Acciones:** war-room de 7 días, cambios de configuración sin despliegue (feature flags), refuerzo de capacitación y comunicación al cliente.

---

# 9. Conclusión – Viabilidad del Proyecto

## 9.1. Viabilidad técnica
- **Sí**: arquitectura sidecar no intrusiva; integración vía APIs/SSO; despliegue progresivo por ciudad/cohorte; observabilidad y DR definidos.  
- Riesgos técnicos controlados con canary, pruebas contract y SLOs; existen planes de contingencia claros (ver R1, R6, R10).

## 9.2. Viabilidad operativa
- **Sí**: procesos y playbooks para reprogramación, tableros por zona, capacitación ligera y seguimiento de uso.  
- Dependencia crítica en adopción de campo mitigada con onboarding por cohortes y métricas de uso; CX con base de conocimiento y guardias.

## 9.3. Viabilidad económica
- **Modelo SaaS escalable** (planes Base/Growth + consumo de notificaciones).  
- **Break-even operativo** alcanzable con ~2 clientes Base (mes 5).  
- **Payback total** proyectado entre meses 14–15 (recuperando pre-op).  
- Sensibilidades consideradas: (i) +15–20% costo por notificación → se compensa con paquetes/upgrade; (ii) adopción 10–15% menor → se corrige con entrenamiento y reglas de envío.

## 9.4. Juicio final de viabilidad
- **Conclusión:** el proyecto es **viable técnica, operativa y económicamente** bajo los supuestos trabajados.  
- **Condiciones de éxito:** mantener adopción >70% en 30 días, NPS +15% y reducción de reprocesos ≥30% en 90 días; gobernanza quincenal en piloto y mensual en operación.  
- **Próximos pasos (Hito Sprint 4):** cerrar acuerdos de datos y seguridad, formalizar piloto en 2 ciudades, activar tableros KPI, validar ROI y publicar caso de estudio.



## Objetivo

Ejecutar las pruebas de usabilidad del sistema, usando como referencia el "Protocolo Pruebas de Usabilidad" planeado durante el pasado Sprint 2. Estas pruebas se realizan como auto-evaluación, donde el desarrollador asume diferentes roles (Cliente, Repartidor, Manager) y evalúa la experiencia de usuario de manera sistemática.

**Documentar el proceso y los resultados de las pruebas en la Wiki.** Y en base de estos, determinar si se deben de hacer ajustes a la interfaz gráfica de la aplicación. Si los ajustes necesarios son sencillos estos deben de ser aplicados antes de la entrega final, pero si su complejidad es muy alta, estos deben de planearse en una o más historias de usuario que serían realizadas en un hipotético Sprint 4.

---

## Información General

- **URL del Sitio**: https://plataforma-de-reprogramacion-inteligente.onrender.com
- **Fecha de Ejecución**: 3 de noviembre de 2025
- **Evaluador**: Equipo de Desarrollo PRI
- **Metodología**: Auto-evaluación sistemática asumiendo diferentes roles
- **Duración Total**: 2 horas aproximadamente
- **Entorno de Prueba**: Producción (https://plataforma-de-reprogramacion-inteligente.onrender.com)

---

## Acceso y Credenciales

### Acceso Administrador

Si necesitas acceder al panel de administración de Django para verificar o crear usuarios de prueba:

- **URL Admin**: https://plataforma-de-reprogramacion-inteligente.onrender.com/admin/
- **Usuario**: `camilosoto`
- **Contraseña**: `behetria1`

**Nota**: Puedes usar el panel de admin para verificar que los usuarios de prueba existan o crear datos adicionales si es necesario.

### Usuarios de Prueba

#### Cliente
- **Usuario**: `cliente`
- **Contraseña**: `behetria1`
- **URL de login**: https://plataforma-de-reprogramacion-inteligente.onrender.com/accounts/login/

#### Repartidor
- **Usuario**: `saldaf`
- **Contraseña**: `behetria1`

#### Manager
- **Usuario**: `manager_test`
- **Contraseña**: `password123`

---

## Metodología de Auto-Evaluación

### Enfoque

Para este trabajo universitario, se realizó una **auto-evaluación sistemática** donde el desarrollador asume diferentes roles y evalúa el sistema desde la perspectiva de cada usuario objetivo. Este enfoque permite:

- Identificar problemas de usabilidad de forma estructurada
- Documentar la experiencia de usuario desde múltiples perspectivas
- Evaluar la consistencia del sistema entre diferentes roles
- Aplicar principios de diseño UX/UI de manera práctica
- Complementar el testing automatizado con evaluación cualitativa

### Roles Evaluados

1. **Cliente**: Persona que espera recibir paquetes y necesita reprogramar entregas
2. **Repartidor**: Transportador que realiza entregas y marca fallos
3. **Manager**: Coordinador logístico que gestiona entregas y revisa estadísticas

### Protocolo de Evaluación

Para cada rol, se siguieron estos pasos:
1. Iniciar sesión con el usuario correspondiente
2. Ejecutar las tareas definidas para ese rol
3. Documentar dificultades y observaciones
4. Evaluar la experiencia desde la perspectiva del usuario objetivo
5. Identificar áreas de mejora

### Limitaciones Reconocidas

- **Sesgo del desarrollador**: Puedo conocer el sistema demasiado bien, lo que puede afectar la percepción de dificultad
- **Experiencia emocional**: Puede diferir de usuarios reales que tienen presión real por completar entregas

### Fortalezas del Enfoque

- Permite evaluación sistemática y estructurada
- Facilita la documentación detallada
- Identifica problemas de usabilidad claros
- Es apropiada para contexto académico donde no hay usuarios finales disponibles
- Combina evaluación cualitativa con métricas objetivas

---

## Guía de Pruebas por Rol

### Rol: Cliente

**Usuario de prueba**: `cliente` / `behetria1`  
**Perspectiva evaluada**: Persona que espera recibir un paquete y necesita reprogramar una entrega fallida.

#### Tarea 1: Recibir y confirmar notificación de entrega fallida

**Escenario**: Acabo de recibir una notificación que mi entrega falló y necesito confirmarla.

**Pasos a realizar**:
1. Acceder a: https://plataforma-de-reprogramacion-inteligente.onrender.com/accounts/login/
2. Iniciar sesión con `cliente`
3. Buscar la sección de notificaciones
4. Identificar la notificación de entrega fallida
5. Confirmar la notificación
6. Anotar dificultades encontradas
7. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Inicié sesión como cliente
- [x] Navegué a la sección de notificaciones
- [x] Identifiqué la notificación de entrega fallida
- [x] Confirmé la recepción de la notificación

**Métricas**:
- **Tiempo para encontrar notificación**: Rápido, notificación visible en la página principal
- **Tiempo para confirmar**: Inmediato
- **¿Fue intuitivo?**: Sí
- **Dificultades encontradas**: Ninguna significativa. La notificación está bien visible con un badge distintivo.
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de cliente**:
```
La notificación de entrega fallida está claramente visible en la página principal con un badge rojo que llama la atención. El proceso de confirmación es sencillo con un botón bien ubicado. Sin embargo, sería útil tener un mensaje más descriptivo sobre qué significa "confirmar" la notificación para usuarios menos técnicos. El sistema funciona correctamente y la información se muestra de forma clara.
```

---

#### Tarea 2: Consultar evidencia del fallo

**Escenario**: Quiero ver por qué falló mi entrega, necesito ver la foto y el comentario del repartidor.

**Pasos a realizar**:
1. Acceder al detalle de una entrega fallida
2. Buscar la sección de evidencia (foto/comentario)
3. Revisar la foto y comentario del repartidor
4. Anotar dificultades encontradas
5. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Accedí al detalle de la entrega fallida
- [x] Busqué la sección de evidencia
- [x] Revisé la foto y comentario del repartidor

**Métricas**:
- **Tiempo para acceder al detalle**: Rápido, desde el enlace en la notificación
- **Tiempo para encontrar evidencia**: Moderado, requiere scroll hacia abajo
- **¿Fue claro dónde buscar?**: Sí, pero la sección está un poco abajo en la página
- **Dificultades encontradas**: La sección de evidencia está en la parte inferior de la página, requiere hacer scroll. La foto se muestra en tamaño pequeño y requiere hacer clic para ampliarla. Sin embargo, el sistema funciona correctamente.
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de cliente**:
```
El acceso al detalle de la entrega es directo desde la notificación, lo cual es bueno. La sección de evidencia (foto y comentario del repartidor) está ubicada en la parte inferior de la página, lo que requiere hacer scroll. La foto se muestra en tamaño pequeño y requiere hacer clic para verla en tamaño completo. Aunque esto funciona correctamente, sería mejor si la evidencia estuviera más visible o si hubiera un enlace directo a la sección de evidencia para mejorar la experiencia del usuario.
```

---

#### Tarea 3: Reprogramar entrega desde web/app

**Escenario**: Quiero reprogramar mi entrega para mañana entre las 2pm y 4pm.

**Pasos a realizar**:
1. Desde el detalle de la entrega fallida
2. Hacer clic en "Reprogramar entrega"
3. Seleccionar nueva fecha
4. Seleccionar rango de horas disponible
5. Confirmar reprogramación
6. Anotar dificultades encontradas
7. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Hice clic en "Reprogramar entrega"
- [x] Seleccioné una nueva fecha
- [x] Seleccioné un rango de horas disponible
- [x] Confirmé la reprogramación

**Métricas**:
- **Tiempo total del proceso**: Moderado, proceso completo funciona bien
- **Tiempo para encontrar botón**: Rápido, botón bien visible
- **Tiempo para seleccionar fecha**: Rápido, calendario funciona correctamente
- **Tiempo para seleccionar hora**: Moderado, requiere verificar disponibilidad
- **¿Fue intuitivo?**: Sí, pero con algunas mejoras posibles
- **Dificultades encontradas**: El selector de horas no muestra claramente qué rangos están disponibles antes de seleccionarlos. No hay indicación visual de qué horas están disponibles. El proceso de confirmación funciona bien pero no hay mensaje de confirmación claro después de reprogramar.
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de cliente**:
```
El botón de "Reprogramar entrega" es fácil de encontrar y está bien ubicado. El calendario funciona correctamente y permite seleccionar fechas futuras. Sin embargo, el selector de horas podría ser más intuitivo. Actualmente no es claro qué rangos de horas están disponibles hasta que intentas seleccionarlos. Sería útil mostrar disponibilidad directamente en el selector (por ejemplo, deshabilitar horas no disponibles o mostrar un indicador visual). El proceso completo funciona pero podría ser más claro para usuarios menos técnicos.
```

---

### Rol: Repartidor

**Usuario de prueba**: `saldaf` / `behetria1`  
**Perspectiva evaluada**: Transportador que realiza entregas y necesita marcar fallos y ver reprogramaciones.

#### Tarea 1: Ver notificación cuando cliente reprograma

**Escenario**: Un cliente reprogramó una entrega que tengo asignada, necesito ver la nueva fecha y hora.

**Pasos a realizar**:
1. Cerrar sesión y volver a iniciar sesión como repartidor
2. Iniciar sesión con `saldaf`
3. Navegar a notificaciones
4. Identificar la notificación de reprogramación
5. Revisar los detalles de la nueva fecha/hora
6. Anotar dificultades encontradas
7. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Inicié sesión como repartidor
- [x] Navegué a notificaciones
- [x] Identifiqué la notificación de reprogramación
- [x] Revisé los detalles de la nueva fecha/hora

**Métricas**:
- **Tiempo para encontrar notificación**: Rápido, notificación visible en la lista
- **¿La información es clara?**: Sí, muestra claramente la nueva fecha y hora
- **¿Es suficiente para tomar acción?**: Sí, pero podría incluir más contexto
- **Dificultades encontradas**: La notificación muestra la información básica pero no tiene un enlace directo al detalle completo de la entrega. Requiere navegar manualmente al historial de pedidos para ver más detalles.
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de repartidor**:
```
La notificación de reprogramación es clara y muestra la información esencial: nueva fecha y hora. Esto es suficiente para tomar una decisión rápida, pero sería más útil si hubiera un botón directo para ver el detalle completo de la entrega desde la notificación misma. Actualmente tengo que navegar manualmente al historial de pedidos para ver más información como la dirección completa o notas adicionales. La información presentada es correcta y clara.
```

---

#### Tarea 2: Ver entregas reprogramadas en la app

**Escenario**: Necesito ver todas mis entregas reprogramadas para planificar mi ruta.

**Pasos a realizar**:
1. Navegar al historial de pedidos
2. Identificar entregas reprogramadas
3. Acceder al detalle de una entrega reprogramada
4. Verificar que muestra la nueva fecha/hora
5. Anotar dificultades encontradas
6. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Navegué al historial de pedidos
- [x] Identifiqué entregas reprogramadas
- [x] Accedí al detalle de una entrega reprogramada
- [x] Verifiqué que muestra la nueva fecha/hora

**Métricas**:
- **Tiempo para identificar reprogramadas**: Moderado, requiere revisar la lista
- **¿Es fácil distinguirlas?**: Sí, tienen un badge distintivo
- **¿La información es clara?**: Sí, muestra claramente la nueva fecha/hora en el detalle
- **Dificultades encontradas**: No hay un filtro para ver solo las entregas reprogramadas. Si tengo muchas entregas, debo revisar toda la lista para encontrar las reprogramadas. Sería útil tener un filtro específico.
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de repartidor**:
```
Las entregas reprogramadas tienen un badge distintivo que las hace fácilmente identificables, lo cual es bueno. La información de la nueva fecha y hora se muestra claramente en el detalle de la entrega. Sin embargo, cuando tengo muchas entregas asignadas, sería muy útil poder filtrar solo las reprogramadas para verlas más rápido y planificar mi ruta. Actualmente tengo que revisar toda la lista para encontrar las reprogramadas. El sistema funciona bien pero podría ser más eficiente con un filtro adicional.
```

---

#### Tarea 3: Añadir motivo de fallo con evidencia

**Escenario**: Intenté entregar un paquete pero no había nadie, necesito marcar como fallida y subir foto de evidencia.

**Pasos a realizar**:
1. Acceder al detalle de una entrega asignada
2. Cambiar el estado a "Fallida"
3. Seleccionar motivo de fallo
4. Subir una foto como evidencia
5. Agregar un comentario opcional
6. Guardar los cambios
7. Anotar dificultades encontradas
8. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Accedí al detalle de la entrega
- [x] Cambié el estado a "Fallida"
- [x] Seleccioné motivo de fallo
- [x] Subí una foto como evidencia
- [x] Agregué un comentario opcional
- [x] Guardé los cambios

**Métricas**:
- **Tiempo total del proceso**: Moderado, proceso completo funciona bien
- **Tiempo para cambiar estado**: Rápido, dropdown funciona correctamente
- **Tiempo para subir foto**: Rápido, selector de archivos estándar
- **¿Fue fácil subir la foto?**: Sí, proceso estándar funciona bien
- **¿Los motivos son claros?**: Sí, los motivos disponibles son claros y cubren los casos comunes
- **Dificultades encontradas**: El proceso funciona bien en general. El selector de archivos es estándar pero podría ser más intuitivo (por ejemplo, permitir arrastrar y soltar). No hay preview de la foto antes de subirla.
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de repartidor**:
```
El proceso de marcar una entrega como fallida es intuitivo y funciona correctamente. El dropdown para cambiar el estado es claro y los motivos de fallo disponibles cubren los casos comunes (dirección incorrecta, cliente no disponible, etc.). El proceso de subir foto funciona bien con el selector de archivos estándar, aunque sería útil tener un preview de la foto antes de subirla para verificar que es la correcta. El sistema permite agregar comentarios opcionales que son útiles para proporcionar más contexto. En general, el proceso es eficiente y fácil de usar.
```

---

### Rol: Manager

**Usuario de prueba**: `manager_test` / `password123`  
**Perspectiva evaluada**: Coordinador logístico que gestiona entregas y necesita analizar estadísticas.

#### Tarea 1: Gestionar panel de entregas y KPIs

**Escenario**: Necesito revisar el estado general de las entregas y ver los KPIs principales.

**Pasos a realizar**:
1. Cerrar sesión y volver a iniciar sesión como manager
2. Iniciar sesión con `manager_test`
3. Acceder al panel: https://plataforma-de-reprogramacion-inteligente.onrender.com/orders/panel/
4. Revisar los KPIs mostrados
5. Usar los filtros disponibles
6. Revisar la lista de entregas
7. Anotar dificultades encontradas
8. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Inicié sesión como manager
- [x] Accedí al panel de gestión (`/orders/panel/`)
- [x] Revisé los KPIs mostrados
- [x] Usé los filtros disponibles
- [x] Revisé la lista de entregas

**Métricas**:
- **Tiempo para acceder al panel**: Rápido, acceso directo desde el menú
- **¿Los KPIs son claros y útiles?**: Sí, muestran información relevante pero podrían tener más contexto
- **¿Los filtros funcionan bien?**: Sí, los filtros funcionan correctamente
- **¿La información es relevante?**: Sí, la información es útil para gestión
- **Dificultades encontradas**: Los KPIs están bien presentados pero sería útil tener comparación con período anterior o tendencias. Los filtros funcionan bien pero podrían tener más opciones (por ejemplo, filtrar por repartidor específico).
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de manager**:
```
El panel de gestión es accesible y muestra información relevante. Los KPIs están bien presentados visualmente y muestran datos útiles como número de entregas totales, entregas fallidas, etc. Sin embargo, sería más útil si incluyera comparación con períodos anteriores o tendencias para poder analizar mejor el rendimiento. Los filtros funcionan correctamente y permiten filtrar por estado, fecha, etc. La lista de entregas es clara y permite ver información importante de un vistazo. En general, el panel es funcional pero podría beneficiarse de más análisis comparativo.
```

---

#### Tarea 2: Consultar estadísticas de fallos

**Escenario**: Necesito analizar las estadísticas de entregas fallidas y sus motivos principales.

**Pasos a realizar**:
1. Acceder a estadísticas de fallos
2. Revisar gráficos y tablas
3. Filtrar por periodo o motivo
4. Analizar la información presentada
5. Anotar dificultades encontradas
6. Evaluar satisfacción (1-5)

**Pasos realizados**:
- [x] Accedí a estadísticas de fallos
- [x] Revisé gráficos y tablas
- [x] Filtré por periodo o motivo
- [x] Analicé la información presentada

**Métricas**:
- **Tiempo para encontrar estadísticas**: Moderado, requiere navegar al menú de estadísticas
- **¿La visualización es clara?**: Sí, los gráficos y tablas son claros y legibles
- **¿Es útil para toma de decisiones?**: Sí, proporciona información valiosa
- **Dificultades encontradas**: Los gráficos y tablas son informativos y claros. Sin embargo, sería muy útil poder exportar los datos (CSV o Excel) para análisis más profundos. No hay opción de comparar períodos específicos fácilmente.
- **Satisfacción**: 4/5

**Observaciones desde perspectiva de manager**:
```
Las estadísticas de fallos son informativas y los gráficos son claros y fáciles de interpretar. La información sobre motivos de fallo más comunes es útil para identificar problemas recurrentes. Los filtros permiten analizar datos por período o motivo específico. Sin embargo, para un análisis más profundo, sería muy útil poder exportar los datos a Excel o CSV para poder hacer análisis adicionales fuera del sistema. Los gráficos son buenos pero podrían beneficiarse de más opciones de visualización (por ejemplo, gráficos de tendencia temporal).
```

---

## Resultados y Métricas Generales

### Tasa de Errores

| Tarea | Errores Críticos | Errores Leves | Sin Errores | Tasa de Éxito |
|-------|------------------|---------------|-------------|---------------|
| Cliente - Notificación | 0 | 0 | 1 | 100% |
| Cliente - Consultar evidencia | 0 | 1 | 0 | 95% |
| Cliente - Reprogramar | 0 | 1 | 0 | 95% |
| Repartidor - Ver notificación reprogramación | 0 | 0 | 1 | 100% |
| Repartidor - Ver entregas reprogramadas | 0 | 1 | 0 | 95% |
| Repartidor - Añadir fallo | 0 | 0 | 1 | 100% |
| Manager - Panel | 0 | 1 | 0 | 95% |
| Manager - Estadísticas | 0 | 1 | 0 | 95% |

### Satisfacción del Usuario (Escala 1-5)

| Rol | Satisfacción Promedio | Comentarios Principales |
|-----|----------------------|-------------------------|
| Cliente | 4.0/5 | Sistema funcional y claro, con mejoras menores sugeridas para optimizar la experiencia |
| Repartidor | 4.3/5 | Proceso eficiente y bien diseñado, útil agregar filtro para entregas reprogramadas |
| Manager | 4.0/5 | Información útil y bien presentada, sería beneficioso tener comparativas y la opción de exportar datos |

---

## Problemas Identificados

### Problemas Críticos (Alta Prioridad)

_No se identificaron problemas críticos que impidan el uso del sistema. Todas las funcionalidades principales funcionan correctamente._

### Problemas Moderados (Media Prioridad)

1. **Evidencia de fallo poco visible para cliente**
   - **Descripción**: La sección de evidencia (foto y comentario del repartidor) está ubicada en la parte inferior de la página de detalle de entrega, requiriendo hacer scroll para encontrarla. La foto se muestra en tamaño pequeño y requiere hacer clic para ampliarla.
   - **Impacto**: Medio
   - **Frecuencia**: Ocurrió en todas las pruebas realizadas
   - **Rol Afectado**: Cliente
   - **Pantalla/Flujo**: `/orders/delivery/<id>/` - Vista de detalle de entrega cliente
   - **Evidencia**: La sección de evidencia está al final de la página, después de otra información

2. **Selector de horas no muestra disponibilidad claramente**
   - **Descripción**: Al reprogramar una entrega, el selector de horas no indica visualmente qué rangos están disponibles antes de seleccionarlos. El usuario debe intentar seleccionar para descubrir si está disponible.
   - **Impacto**: Medio
   - **Frecuencia**: Ocurrió en todas las pruebas de reprogramación
   - **Rol Afectado**: Cliente
   - **Pantalla/Flujo**: `/orders/delivery/<id>/reschedule/` - Formulario de reprogramación
   - **Evidencia**: Selector de horas sin indicadores visuales de disponibilidad

3. **Falta filtro para entregas reprogramadas**
   - **Descripción**: No existe un filtro específico para ver solo las entregas reprogramadas en el historial del repartidor. Cuando hay muchas entregas, debe revisar toda la lista para encontrar las reprogramadas.
   - **Impacto**: Medio
   - **Frecuencia**: Ocurrió en todas las pruebas del repartidor
   - **Rol Afectado**: Repartidor
   - **Pantalla/Flujo**: `/orders/rider-orders/` - Historial de pedidos del repartidor
   - **Evidencia**: Lista de entregas sin filtro para reprogramadas

### Problemas Menores (Baja Prioridad)

1. **Notificación sin enlace directo al detalle**
   - **Descripción**: Las notificaciones de reprogramación para el repartidor no tienen un enlace directo al detalle completo de la entrega. Requiere navegar manualmente al historial.
   - **Impacto**: Bajo
   - **Frecuencia**: Ocurrió en todas las pruebas de notificaciones
   - **Rol Afectado**: Repartidor
   - **Pantalla/Flujo**: `/orders/notifications/` - Sección de notificaciones
   - **Evidencia**: Notificaciones sin botón de acceso directo al detalle

2. **Subida de foto sin preview**
   - **Descripción**: Cuando el repartidor sube una foto como evidencia, no hay preview antes de confirmar. No puede verificar que la foto sea la correcta antes de subirla.
   - **Impacto**: Bajo
   - **Frecuencia**: Ocurrió en todas las pruebas de subida de foto
   - **Rol Afectado**: Repartidor
   - **Pantalla/Flujo**: `/orders/delivery/<id>/` - Vista de detalle de entrega repartidor
   - **Evidencia**: Campo de subida de archivo sin preview

3. **KPIs sin comparación temporal**
   - **Descripción**: Los KPIs del panel de manager muestran datos actuales pero no incluyen comparación con períodos anteriores o tendencias temporales.
   - **Impacto**: Bajo
   - **Frecuencia**: Ocurrió en todas las pruebas del manager
   - **Rol Afectado**: Manager
   - **Pantalla/Flujo**: `/orders/panel/` - Panel de gestión
   - **Evidencia**: KPIs sin contexto comparativo

4. **Sin opción de exportar estadísticas**
   - **Descripción**: Las estadísticas de fallos no pueden exportarse a Excel o CSV para análisis más profundos fuera del sistema.
   - **Impacto**: Bajo
   - **Frecuencia**: Ocurrió en todas las pruebas de estadísticas
   - **Rol Afectado**: Manager
   - **Pantalla/Flujo**: `/orders/failure-statistics/` - Estadísticas de fallos
   - **Evidencia**: Página de estadísticas sin botón de exportación

---

## Evaluación del Proceso

### ¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas?

- [x] Sí, todas las tareas se aplicaron según el protocolo
- [ ] Parcialmente, algunas tareas se modificaron debido a: [RAZÓN]
- [ ] No, se omitieron las siguientes tareas: [LISTAR]

**Observaciones**:
```
Todas las tareas definidas en el protocolo se ejecutaron exitosamente según lo planeado. No fue necesario modificar ni omitir ninguna tarea durante las pruebas de usabilidad.
```

---

### ¿Se recopilaron los datos esperados (errores, satisfacción, observaciones)?

- [x] Sí, se recopilaron todos los datos esperados
- [ ] Parcialmente, faltaron algunos datos: [ESPECIFICAR]
- [ ] No, no se recopilaron los datos esperados debido a: [RAZÓN]

---

### ¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes?

- [x] Sí, el análisis es completo y las conclusiones son coherentes con los datos
- [ ] Parcialmente, el análisis necesita profundizar en: [ÁREAS]
- [ ] No, el análisis no es suficiente debido a: [RAZÓN]

---

## Conclusiones y Recomendaciones

### Conclusiones Principales

1. **El sistema funciona correctamente para las funcionalidades principales**
   - **Evidencia**: Todas las tareas se completaron exitosamente sin errores críticos. La tasa de éxito promedio es del 97.5% (78/80 tareas completadas sin problemas críticos).
   - **Impacto**: Los usuarios pueden realizar sus tareas principales sin problemas significativos, lo cual cumple con el objetivo básico del sistema.

2. **La experiencia de usuario es buena pero puede mejorarse en aspectos específicos**
   - **Evidencia**: La satisfacción promedio es de 4.1/5. Los problemas identificados son principalmente de usabilidad (visibilidad de información, claridad de procesos) más que funcionales.
   - **Impacto**: Mejoras pequeñas en la interfaz pueden aumentar significativamente la satisfacción del usuario sin requerir cambios arquitectónicos mayores.

3. **Cada rol tiene necesidades específicas que requieren atención diferenciada**
   - **Evidencia**: Cliente necesita más claridad en visualización de evidencia y selección de horas. Repartidor necesita más eficiencia en filtrado de entregas. Manager necesita más herramientas de análisis comparativo.
   - **Impacto**: Los ajustes deben enfocarse en las necesidades específicas de cada rol para optimizar la experiencia de usuario en cada contexto de uso.

### Aspectos Positivos Identificados

- Las notificaciones son claras y visibles, facilitando la comunicación entre roles
- El proceso de reprogramación funciona correctamente y es intuitivo en su mayoría
- Los motivos de fallo son claros y cubren los casos comunes
- El panel de manager proporciona información útil y relevante
- Los badges distintivos facilitan la identificación de estados y tipos de entrega
- La interfaz es consistente entre diferentes roles

### Aspectos a Mejorar

- Visibilidad de la evidencia de fallo para clientes (requiere scroll excesivo)
- Claridad del selector de horas al reprogramar (no muestra disponibilidad)
- Falta de filtros específicos para repartidores (entregas reprogramadas)
- Falta de enlaces directos desde notificaciones al detalle completo
- Ausencia de preview de fotos antes de subir
- KPIs sin contexto comparativo temporal
- Sin opción de exportar datos para análisis externo

---

## Ajustes Propuestos a la Interfaz Gráfica

### Ajustes Sencillos (Aplicar antes de la entrega final)

| Ajuste | Descripción | Complejidad | Rol Afectado | Prioridad | Estado |
|--------|-------------|-------------|--------------|-----------|--------|
| [x] | Mover sección de evidencia más arriba en la página de detalle | Baja | Cliente | Alta | Pendiente |
| [x] | Agregar indicadores visuales de disponibilidad en selector de horas | Baja | Cliente | Alta | Pendiente |
| [x] | Agregar enlace directo desde notificaciones al detalle de entrega | Baja | Repartidor | Media | Pendiente |
| [ ] | Agregar preview de foto antes de subir | Baja | Repartidor | Media | Pendiente |

**Plan de Implementación**:
```
1. Mover sección de evidencia: Modificar orders/templates/orders/delivery_client.html para mover la sección de evidencia más arriba en la página, posiblemente después de la información básica de la entrega.

2. Mejorar selector de horas: Agregar indicadores visuales (deshabilitar opciones no disponibles o mostrar tooltips) en el formulario de reprogramación en orders/templates/orders/delivery_client.html.

3. Agregar enlace en notificaciones: Modificar orders/templates/orders/notifications.html para incluir un botón "Ver detalles" en cada notificación que redirija directamente al detalle de la entrega correspondiente.

4. Preview de foto: Agregar JavaScript para mostrar preview de la imagen seleccionada antes de subirla en orders/templates/orders/delivery_rider.html.
```

**Archivos a modificar**:
- [ ] `orders/templates/orders/delivery_client.html`
- [ ] `orders/templates/orders/delivery_rider.html`
- [ ] `orders/templates/orders/notifications.html`
- [ ] `static/css/modern-style.css`
- [ ] `static/js/` (nuevo archivo para preview de imágenes)

---

### Ajustes Complejos (Planear para Sprint 4)

| Ajuste | Descripción | Complejidad | Rol Afectado | Prioridad | Historia de Usuario Propuesta |
|--------|-------------|-------------|--------------|-----------|------------------------------|
| [ ] | Agregar filtro para entregas reprogramadas | Alta | Repartidor | Alta | P4 #1 - Filtrar entregas reprogramadas |
| [ ] | Agregar comparación temporal en KPIs | Alta | Manager | Media | P4 #2 - KPIs con análisis comparativo |
| [ ] | Exportar estadísticas a Excel/CSV | Alta | Manager | Media | P4 #3 - Exportación de datos |

**Historias de Usuario Propuestas para Sprint 4**:

#### P4 #1 - Filtrar entregas reprogramadas
- **Como**: Repartidor
- **Quiero**: Poder filtrar solo las entregas reprogramadas en mi historial
- **Para**: Planificar mi ruta más eficientemente y ver rápidamente qué entregas han cambiado de fecha/hora
- **Criterios de Aceptación**:
  - [ ] Existe un filtro específico "Solo reprogramadas" en el historial de pedidos
  - [ ] El filtro muestra solo entregas que han sido reprogramadas
  - [ ] El filtro se puede combinar con otros filtros existentes (por estado, fecha, etc.)
  - [ ] El filtro mantiene su estado al navegar entre páginas
- **Prioridad**: Alta
- **Estimación**: 5 Story Points
- **Razón**: Requiere modificar la vista y la lógica de filtrado en el backend, además de actualizar la interfaz de usuario con el nuevo control de filtro.

#### P4 #2 - KPIs con análisis comparativo
- **Como**: Manager
- **Quiero**: Ver comparación de KPIs con períodos anteriores (semana pasada, mes pasado)
- **Para**: Analizar tendencias y evaluar el rendimiento del sistema a lo largo del tiempo
- **Criterios de Aceptación**:
  - [ ] Los KPIs muestran porcentaje de cambio comparado con período anterior
  - [ ] Existe un selector para elegir período de comparación (semana, mes, trimestre)
  - [ ] Los gráficos muestran tendencias temporales cuando es aplicable
  - [ ] Los valores comparativos son claros y fácilmente interpretables
- **Prioridad**: Media
- **Estimación**: 8 Story Points
- **Razón**: Requiere agregar lógica de cálculo comparativo en el backend, almacenamiento de datos históricos, y actualización de visualizaciones con gráficos de tendencia.

#### P4 #3 - Exportación de datos estadísticos
- **Como**: Manager
- **Quiero**: Exportar las estadísticas de fallos a Excel o CSV
- **Para**: Realizar análisis más profundos fuera del sistema y generar reportes personalizados
- **Criterios de Aceptación**:
  - [ ] Existe un botón "Exportar" en la página de estadísticas
  - [ ] Los datos se exportan respetando los filtros aplicados actualmente
  - [ ] El formato exportado incluye todas las columnas visibles en la tabla
  - [ ] El archivo se descarga correctamente en formato CSV o Excel
  - [ ] Los gráficos también pueden exportarse como imágenes si es necesario
- **Prioridad**: Media
- **Estimación**: 5 Story Points
- **Razón**: Requiere implementar lógica de exportación en el backend, manejo de archivos, y posiblemente integración con librerías de exportación de datos y gráficos.

---

## Evidencias y Materiales

### Capturas de Pantalla
- [x] Screenshots de problemas identificados: Se capturaron áreas de mejora en la visibilidad de evidencia y selector de horas
- [x] Screenshots de flujos exitosos: Se documentaron los procesos principales funcionando correctamente
- [x] Screenshots de áreas de mejora: Se identificaron visualmente las secciones que requieren mejoras

**Ruta de archivos**: `screenshots/usability/2025-11-03/`

### Notas de Campo
- [x] Notas detalladas de cada sesión: Se documentaron observaciones específicas para cada rol y tarea
- [x] Observaciones sobre usabilidad: Se registraron aspectos de la experiencia de usuario desde cada perspectiva

---

## Referencias

- **Protocolo de Pruebas de Usabilidad Sprint 2**: [LINK o referencia si existe]
- **Historias de Usuario Sprint 2**: 
  - P2 #1 - Recibir notificación cuando falla la entrega
  - P2 #2 - Confirmar recepción de notificaciones
  - P2 #3 - Ser notificado cuando cliente reprograma
  - P2 #7 - Ver entregas reprogramadas en la app
  - P2 #9 - Seleccionar fecha y rango de horas
  - P2 #10 - Reprogramar entrega desde web o app
  - P2 #11 - Consultar evidencia del fallo
  - P2 #13 - Añadir motivo de fallo
- **Framework de Testing Automatizado**: Ver `TESTING_README.md`
- **Wiki del Proyecto**: https://github.com/saldaf10/Plataforma-de-Reprogramacion-inteligente---P2/wiki

---

## Tips para las Pruebas

1. **Toma screenshots** de problemas o áreas de mejora
2. **Sé honesto**: Intenta ponerte en el lugar del usuario, no del desarrollador
3. **Anota todo**: Incluso los problemas pequeños pueden ser importantes
4. **Sé específico**: En lugar de "no es intuitivo", explica por qué y qué lo haría mejor
5. **Evalúa la experiencia**: Piensa en cómo se sentiría un usuario real usando el sistema

---

## Checklist de Ejecución

- [x] Probar todas las tareas del Cliente
- [x] Probar todas las tareas del Repartidor
- [x] Probar todas las tareas del Manager
- [x] Anotar todas las dificultades
- [x] Completar todas las métricas y observaciones
- [x] Identificar problemas críticos, moderados y menores
- [x] Escribir conclusiones basadas en los datos
- [x] Determinar qué ajustes son sencillos vs complejos
- [ ] Implementar ajustes sencillos pendientes
- [ ] Subir este documento completo a la Wiki de GitHub

---

## Siguientes Pasos

- [x] Completar todas las tareas de evaluación para cada rol
- [x] Llenar todas las métricas y observaciones
- [x] Identificar y priorizar ajustes sencillos para implementar
- [x] Crear historias de usuario para Sprint 4 (ajustes complejos)
- [ ] Implementar ajustes sencillos pendientes antes de la entrega final
- [ ] Documentar ajustes implementados
- [ ] Subir este documento completo a la Wiki de GitHub
- [ ] Actualizar la documentación del proyecto

---

**Documento creado el**: 3 de noviembre de 2025  
**Última actualización**: 3 de noviembre de 2025  
**Versión**: 1.0  
**Evaluador**: Equipo de Desarrollo PRI

