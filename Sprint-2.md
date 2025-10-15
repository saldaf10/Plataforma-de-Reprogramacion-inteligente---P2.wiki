# 1. Estrategia de Marketing y Ventas

**Público objetivo (B2B):** empresas de paquetería y operadores 3PL con alto volumen de última milla; áreas de Operaciones, Servicio al Cliente y TI.  
**Propuesta de valor:** reprogramación inteligente que reduce reprocesos y mejora NPS sin tocar el core logístico (solución sidecar).

**Posicionamiento.** “Módulo liviano de reprogramación para última milla”: integración periférica, adopción rápida y ROI en menos de un trimestre mediante reducción de reintentos, caída de llamadas a call center y mejor cumplimiento de SLA.

**Mensajes por rol**
- Operaciones: menos reintentos, mayor productividad por ruta, mejor SLA.
- Servicio al Cliente: menos llamadas y tiempos de espera por reprogramación inmediata.
- TI: sidecar con API y SSO; no modifica sistemas core.
- Gerencia: impacto directo en OPEX y en SLA contractuales.

**Go-to-Market**
1) Cuenta ancla (Piloto 30–60 días): 2–3 ciudades; 60–100 repartidores; reporte de impacto (tasa de reintentos, contacto exitoso, tiempo a reprogramación, NPS por evento).  
2) Venta consultiva: discovery → demo → POC con datos reales → propuesta → comité (Operaciones + CX + TI).  
3) Prueba de valor sin riesgo: contrato mensual sin permanencia los primeros 3 meses; cobro por usuario activo y por paquetes de notificaciones.  
4) Contenido y evidencia: caso de estudio del piloto, webinar técnico con TI, ficha de integración y guía de change management para jefes de zona.

**Canales.** Venta directa account-based; alianzas con integradores de última milla/ERP logístico; presencia en eventos sectoriales y comunidades.

**Indicadores de éxito de negocio.** −30% costos por entregas fallidas; +15% NPS en canal de entregas.

---

# 2. Finanzas

> Estructura: pre-operación (única vez), operación mensual, proyección 12 meses y punto de equilibrio.

## 2.1. Presupuesto de pre-operación (única vez)

| Rubro                                            | Propio (equipo) | Otras fuentes | TOTAL (COP) |
|--------------------------------------------------|----------------:|--------------:|------------:|
| Personal (descubrimiento, UX, dev, QA – 10 sem)  |               0 |    48,000,000 |  48,000,000 |
| Equipos (laptops y periféricos)                  |       6,000,000 |             0 |   6,000,000 |
| Software (repos, monitoreo, error tracking 3m)   |               0 |     3,000,000 |   3,000,000 |
| Materiales / salidas de campo (piloto)           |       2,000,000 |             0 |   2,000,000 |
| Servicios técnicos (API/SSO para POC)            |               0 |     8,000,000 |   8,000,000 |
| Publicaciones / dominio / SSL / legal básico     |               0 |     2,500,000 |   2,500,000 |
| **TOTAL**                                        |   **8,000,000** | **61,500,000**| **69,500,000** |

## 2.2. Presupuesto de la operación (mensual)

**Costos fijos**

| Rubro                                           | Valor mensual (COP) |
|-------------------------------------------------|--------------------:|
| Infraestructura cloud (app + DB + logs prod)    |           2,200,000 |
| Observabilidad (APM/logs básicos)               |             600,000 |
| Soporte y éxito del cliente (0.5 FTE)           |           3,500,000 |
| Gestión/administración (contabilidad/licencias) |             700,000 |
| **Subtotal fijos**                              |         **7,000,000** |

**Costos variables**

| Rubro                                       | Valor unitario          |
|---------------------------------------------|-------------------------|
| Notificaciones (SMS/WhatsApp)               | ~ COP 110 por envío     |
| Almacenamiento/logs extra (sobre cuota)     | COP 350 por GB          |
| Soporte ampliado (SLA 24/7)                 | COP 120,000 por hora    |

## 2.3. Primer año de operación (proyección 12 meses)

**Tipo de servicio y valor de venta**

| Producto / Servicio                                     | Valor                    |
|---------------------------------------------------------|--------------------------|
| Suscripción Base (≤120 usuarios; 40k notificaciones)    | 4,500,000 COP / mes      |
| Plan Growth (≤300 usuarios; 120k notificaciones)        | 8,500,000 COP / mes      |
| Exceso de notificaciones                                | 120 COP / envío          |
| Servicios Pro (integración/SSO/analytics)               | Paquetes / horas         |

**Supuestos comerciales**
- Mes 1–2: Piloto sin facturación (o fee simbólico) para caso de estudio.  
- Mes 3–4: 1 cliente en Base.  
- Mes 5–6: +1 cliente Base (2 en total).  
- Mes 7–8: +1 cliente Growth (3 clientes totales).  
- Mes 9–12: +1 cliente Base (4 clientes totales: 2 Base, 2 Growth).  
- Uso de notificaciones dentro de la bolsa; 10% de exceso desde mes 9.

**Tabla mensual (COP)**

| Mes | Clientes (Base/Growth) | Ingresos   | Egresos (fijos+vars) | Resultado     |
|----:|------------------------:|-----------:|---------------------:|--------------:|
| 1   | Piloto (0/0)            |         0  |            7,000,000 |    -7,000,000 |
| 2   | Piloto (0/0)            |         0  |            7,000,000 |    -7,000,000 |
| 3   | 1/0                     |  4,500,000 |            7,300,000 |    -2,800,000 |
| 4   | 1/0                     |  4,500,000 |            7,300,000 |    -2,800,000 |
| 5   | 2/0                     |  9,000,000 |            7,600,000 |     1,400,000 |
| 6   | 2/0                     |  9,000,000 |            7,600,000 |     1,400,000 |
| 7   | 2/1                     | 17,500,000 |            8,000,000 |     9,500,000 |
| 8   | 2/1                     | 17,500,000 |            8,000,000 |     9,500,000 |
| 9   | 3/1                     | 22,000,000 |            8,700,000 |    13,300,000 |
| 10  | 3/1                     | 22,000,000 |            8,700,000 |    13,300,000 |
| 11  | 3/1                     | 22,000,000 |            8,700,000 |    13,300,000 |
| 12  | 3/1                     | 22,000,000 |            8,700,000 |    13,300,000 |

**Totales año 1**
- Ingresos: 150,000,000 COP  
- Egresos: 94,600,000 COP  
- Resultado neto operación: 55,400,000 COP  
- Capex / Pre-op (única vez): 69,500,000 COP  
- Resultado acumulado año 1 (después de pre-op): −14,100,000 COP

## 2.4. Balance y punto de equilibrio

- Break-even operativo: con costos fijos ≈ 7.0M y margen bruto medio ~60% (desde M7), se alcanza en Mes 5 (2 clientes Base).  
- Payback total (recuperando pre-op): Mes 14–15, con retención ≥95% y 1–2 cuentas nuevas en H2.  
- Gestión del margen: ante mayor uso de notificaciones, ofrecer upsell a Growth o bolsas prepagadas.

# 3 Protocolo Pruebas De Usabilidad

## 3.1) Tareas planteadas (vinculadas a Historias de Usuario)

### Rol: Cliente

- T1. Reprogramar desde enlace (SMS/WhatsApp Simulado en la plataforma) — HU‑1, HU‑2, HU‑4, HU‑6: abrir el enlace recibido, escoger fecha y franja horaria disponible y confirmar la reprogramación.

Proyección esperada: reprograma dentro del Acuerdo de Nivel de Servicio (ANS).

- T2. Modificar dirección de entrega — HU‑5: actualizar la dirección y validar que quede guardada.

Proyección esperada: dirección válida registrada.

- T3. Ver evidencia del fallo — HU‑17: abrir el pedido fallido y revisar foto y nota del repartidor como evidencias para el reporte.

Proyección esperada: evidencia visible y comprensible.

### Rol: Repartidor

- T4. Registrar entrega fallida con motivo + foto — HU‑8, HU‑9, HU‑10: seleccionar motivo estándar, añadir nota y subir imagen.

Proyección esperada: registro creado con campos obligatorios completos.

- T5. Ver confirmación de reprogramación — HU‑3: visualizar que el pedido quedó reprogramado en la ruta.

### Rol: Coordinador

- T6. Analizar entregas fallidas de hoy — HU‑11, HU‑12: filtrar “fallidas hoy” e identificar top‑3 motivos.

Proyección esperada: identifica motivos y volumen.

- T7. Reordenar reintentos por ubicación — HU‑13: priorizar reintentos por sector y reasignar.

### Rol: Servicio al cliente

- T8. Consultar historial y estado de un pedido — HU‑15, HU‑16, HU‑17: buscar por código o teléfono, ver motivo, evidencia y estado; confirmar si está reprogramado.

### Proyección esperada: localiza el pedido y verifica el estado sin pasos innecesarios.

## 3.2) Hipótesis de prueba (por tarea/HU)

- H1 (T1 — HU‑1/2/4/6): El flujo desde enlace único se completa sin ambigüedad y dentro del tiempo objetivo.

- H2 (T2 — HU‑5): La modificación de dirección es entendible y la validación previene errores comunes.

- H3 (T3 — HU‑17): La sección de evidencia (foto/nota) se encuentra y se interpreta sin ayuda.

- H4 (T4 — HU‑8/9/10): Los motivos son claros y el registro con foto/nota se completa sin confusión.

- H5 (T6 — HU‑11/12): El dashboard permite identificar motivos frecuentes sin capacitación adicional.

- H6 (T8 — HU‑15/16/17): El agente obtiene trazabilidad completa (motivo, evidencia, estado) con una única búsqueda.

## 3.3) Preguntas de investigación (alineadas a tareas/HU)

Descubribilidad (T1): ¿Se identifica sin fricción el CTA de reprogramar/confirmar?

Comprensión de errores (T1): ¿El mensaje al elegir fecha fuera del ANS se entiende y guía la corrección?

Claridad de evidencia (T3): ¿Foto y nota explican la causa del fallo?

Control operativo (T6/T7): ¿El panel permite detectar motivos y priorizar reintentos con rapidez?

Trazabilidad (T8): ¿El agente accede a motivo, evidencia y estado sin pasos redundantes?

3.4) Criterios de evaluación (medibles)

Tasa de éxito por tarea: sin ayuda / con ayuda mínima.

Tiempo objetivo:

T1 ≤ 2 min, T2 ≤ 2 min, T3 ≤ 45 s, T4 ≤ 90 s, T5 ≤ 60 s, T6 ≤ 2 min, T7 ≤ 3 min, T8 ≤ 90 s.

Errores: críticos / no críticos.

Satisfacción posterior: Escala de Usabilidad del Sistema (EUS), UMUX‑Lite y Índice Neto de Promotores (INP) para clientes.

Criterios para avanzar: Éxito ≥ 85% sin ayuda en T1, T4, T6, T8; EUS ≥ 68 o UMUX‑Lite ≥ 70.