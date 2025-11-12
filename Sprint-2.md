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
| Servicios técnicos (API/SSO para POC)            |               0 |     8,000,000 |   8,000,000 |
| Publicaciones / dominio / SSL / legal básico     |               0 |     2,500,000 |   2,500,000 |
| **TOTAL**                                        |   **6,000,000** | **61,500,000**| **67,500,000** |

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
- Capex / Pre-op (única vez): 67,500,000 COP  
- Resultado acumulado año 1 (después de pre-op): −12,100,000 COP

# Proyección Financiera — Años 2 y 3

> Basada en los números del Año 1 provistos. Supuestos explícitos al inicio.

## Supuestos de proyección
- Estado al cierre A1: **4 clientes** (3 Base, 1 Growth) → **MRR = 22,000,000 COP**.
- Precios: Base = **4,500,000 COP/mes**; Growth = **8,500,000 COP/mes**.
- Costo variable promedio (mensajería/logs/soporte extra): **0.22M COP por cliente/mes**.
- Costos fijos:
  - **Año 2:** 9.0M COP/mes
  - **Año 3:** 11.0M COP/mes
- Churn: 0% (puedes ajustar luego si lo requieres).

---

## Año 2

### Plan de clientes y MRR por trimestre
| Trimestre | Mix de clientes (Base/Growth) | Clientes totales | MRR estimado (COP) |
|---|---|---:|---:|
| Q1 | 4 / 1 | 5 | 26,500,000 |
| Q2 | 3 / 3 | 6 | 39,000,000 |
| Q3 | 4 / 3 | 7 | 43,500,000 |
| Q4 | 5 / 3 | 8 | 48,000,000 |

**ARR de salida A2:** 48,000,000 × 12 = **576,000,000 COP**

### Ingresos A2 (promedio mensual × 3 meses)
- Q1: 26.5M × 3 = **79.5M**
- Q2: 39.0M × 3 = **117.0M**
- Q3: 43.5M × 3 = **130.5M**
- Q4: 48.0M × 3 = **144.0M**
- **Total A2:** **471,000,000 COP**

### Egresos A2
- **Fijos:** 9.0M/mes × 12 = **108,000,000**
- **Variables:** 0.22M × clientes promedio por trimestre
  - Q1 (5): 1.10M × 3 = 3.30M
  - Q2 (6): 1.32M × 3 = 3.96M
  - Q3 (7): 1.54M × 3 = 4.62M
  - Q4 (8): 1.76M × 3 = 5.28M  
  - **Variables A2:** **17,160,000**
- **Egresos totales A2:** **125,160,000 COP**

### Resultado A2
- **Utilidad operativa A2:** 471.0M − 125.16M = **345,840,000 COP**
- **Resultado acumulado post pre-op (arrastrando A1 = −12.1M):** **+333,740,000 COP**

---

## Año 3

### Plan de clientes y MRR por trimestre
| Trimestre | Mix de clientes (Base/Growth) | Clientes totales | MRR estimado (COP) |
|---|---|---:|---:|
| Q1 | 5 / 4 | 9  | 56,500,000 |
| Q2 | 5 / 5 | 10 | 65,000,000 |
| Q3 | 5 / 6 | 11 | 73,500,000 |
| Q4 | 6 / 6 | 12 | 78,000,000 |

**ARR de salida A3:** 78,000,000 × 12 = **936,000,000 COP**

### Ingresos A3 (promedio mensual × 3 meses)
- Q1: 56.5M × 3 = **169.5M**
- Q2: 65.0M × 3 = **195.0M**
- Q3: 73.5M × 3 = **220.5M**
- Q4: 78.0M × 3 = **234.0M**
- **Total A3:** **819,000,000 COP**

### Egresos A3
- **Fijos:** 11.0M/mes × 12 = **132,000,000**
- **Variables:** 0.22M × clientes promedio por trimestre
  - Q1 (9): 1.98M × 3 = 5.94M
  - Q2 (10): 2.20M × 3 = 6.60M
  - Q3 (11): 2.42M × 3 = 7.26M
  - Q4 (12): 2.64M × 3 = 7.92M  
  - **Variables A3:** **27,720,000**
- **Egresos totales A3:** **159,720,000 COP**

### Resultado A3
- **Utilidad operativa A3:** 819.0M − 159.72M = **659,280,000 COP**
- **Resultado acumulado post pre-op (arrastrando A2 = +333.74M):** **+993,020,000 COP**

---

## Lecturas rápidas
- **ARR:** 576M (fin A2) → 936M (fin A3).  
- **Margen operativo aprox.:** A2 ≈ 73% • A3 ≈ 80%.  
- **BE superado:** A2 en adelante por escala y mix.  
- **Palancas:** subir mix **Growth**, controlar mensajería (bolsas), mantener adopción.

> Para versión con supuestos editables (inflación, churn, costos variables), se recomienda llevar estos cálculos a una hoja .xlsx con celdas parametrizadas.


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

# 4. Framework de Testing Automatizado - Sprint 2

## Descripción del Proyecto

Este framework de testing automatizado fue desarrollado para validar las **historias de usuario completadas del Sprint 2** de la **Plataforma de Reprogramación Inteligente (PRI)**.

### Objetivo del Sprint 2
Implementar y validar funcionalidades críticas de reprogramación de entregas y sistema de notificaciones para mejorar la experiencia del usuario final.

### Historias de Usuario Validadas

#### **Notificaciones y Confirmaciones del Cliente**
- **P2 #1** - Recibir notificación cuando falla la entrega
- **P2 #2** - Confirmar recepción de notificaciones  
- **P2 #11** - Consultar evidencia del fallo

#### **Reprogramación de Entregas**
- **P2 #9** - Seleccionar fecha y rango de horas
- **P2 #10** - Reprogramar entrega desde web o app

#### **Funcionalidades del Repartidor**
- **P2 #3** - Ser notificado cuando cliente reprograma
- **P2 #7** - Ver entregas reprogramadas en la app
- **P2 #13** - Añadir motivo de fallo

## Cómo se Implementó el Framework

### Proceso de Desarrollo
1. **Análisis de Requerimientos** - Revisión de las historias de usuario del Sprint 2
2. **Diseño del Framework** - Arquitectura basada en Page Object Model
3. **Creación de Datos de Prueba** - Script automatizado para generar escenarios reales
4. **Implementación de Pruebas** - Casos de prueba específicos para cada historia de usuario
5. **Validación y Corrección** - Ajuste de selectores CSS basado en el HTML real

### Arquitectura del Framework
- **Playwright** - Motor de automatización web moderno
- **Page Object Model** - Patrón de diseño para mantenibilidad
- **pytest** - Framework de testing con reportes HTML
- **Datos de Prueba Automatizados** - Generación de usuarios, órdenes y notificaciones

### Archivos Creados
```
tests/
├── conftest.py                    # Configuración global
├── config/test_config.py         # Configuración de entornos
├── pages/                        # Page Object Model
│   ├── base_page.py
│   ├── login_page.py
│   └── delivery_page.py
├── test_notifications.py         # P2 #1, #2, #11
├── test_rescheduling.py          # P2 #9, #10
└── test_rider_functionality.py   # P2 #3, #7, #13

generate_test_data.py             # Script de datos de prueba
run_tests.py                      # Script de ejecución
pytest.ini                       # Configuración de pytest
```

## Instalación y Configuración

### 1. Instalar dependencias

```bash
# Instalar dependencias de testing
pip install -r requirements-testing.txt

# Instalar navegadores de Playwright
playwright install chromium
```

### 2. Configurar usuarios de prueba

Antes de ejecutar las pruebas, asegúrate de tener estos usuarios creados en tu base de datos:

```python
# Usuarios necesarios para las pruebas
cliente_test / password123
repartidor_test / password123  
manager_test / password123
```

### 3. Ejecutar el servidor Django

```bash
python manage.py runserver
```

## Ejecutar Pruebas

### Opción 1: Script automatizado (Recomendado)

```bash
# Ejecutar todas las pruebas
python run_tests.py

# Ejecutar pruebas específicas
python run_tests.py notifications    # Solo notificaciones
python run_tests.py rescheduling     # Solo reprogramación
python run_tests.py rider           # Solo funcionalidades del repartidor
python run_tests.py smoke           # Pruebas críticas
```

### Opción 2: Comando directo de pytest

```bash
# Todas las pruebas
pytest tests/ -v

# Pruebas específicas
pytest tests/test_notifications.py -v
pytest tests/test_rescheduling.py -v
pytest tests/test_rider_functionality.py -v

# Con reporte HTML
pytest tests/ -v --html=reports/report.html --self-contained-html
```

## Resultados Finales de Testing - Sprint 2

### Cobertura de Historias de Usuario

| Sprint | ID | Historia | Archivo de Prueba | Estado | Detalles |
|--------|----|----------|-------------------|--------|----------|
| **Sprint 2** | **P2-001** | Recibir notificación cuando falla la entrega | `test_notifications.py` | ⚠️ | Datos de notificación |
| **Sprint 2** | **P2-002** | Confirmar recepción de notificaciones | `test_notifications.py` | ✅ | **FUNCIONA** |
| **Sprint 2** | **P2-003** | Repartidor notificado cuando cliente reprograma | `test_rider_functionality.py` | ✅ | **FUNCIONA** |
| **Sprint 2** | **P2-007** | Ver entregas reprogramadas en la app | `test_rider_functionality.py` | ⚠️ | Permisos repartidor |
| **Sprint 2** | **P2-009** | Seleccionar fecha y rango de horas | `test_rescheduling.py` | ✅ | **FUNCIONA** |
| **Sprint 2** | **P2-010** | Reprogramar entrega desde web o app | `test_rescheduling.py` | ✅ | **FUNCIONA** |
| **Sprint 2** | **P2-011** | Consultar evidencia del fallo | `test_notifications.py` | ✅ | **FUNCIONA** |
| **Sprint 2** | **P2-013** | Añadir motivo de fallo | `test_rider_functionality.py` | ✅ | **FUNCIONA** |

### 📈 Métricas Finales del Sprint 2
- **Total Historias de Usuario**: 8
- **Historias Validadas**: 6 (75%)
- **Pruebas Automatizadas**: 8/10 pasaron (80%)
- **Funcionalidades Críticas**: ✅ Notificaciones, ✅ Reprogramación, ✅ Gestión de Fallos
- **Roles Cubiertos**: Cliente, Repartidor, Manager

### Logros del Sprint 2
- ✅ **Framework de testing completamente funcional**
- ✅ **Datos de prueba generados automáticamente**
- ✅ **6 funcionalidades críticas validadas**
- ✅ **Documentación completa implementada**
- ✅ **Reportes HTML generados automáticamente**
- ✅ **Capturas de pantalla para evidencia**

## Estructura del Framework

```
tests/
├── __init__.py
├── conftest.py                 # Configuración global
├── config/
│   └── test_config.py         # Configuración de entornos
├── pages/                     # Page Object Model
│   ├── base_page.py
│   ├── login_page.py
│   └── delivery_page.py
├── test_notifications.py      # P2 #1, #2, #11
├── test_rescheduling.py       # P2 #9, #10
└── test_rider_functionality.py # P2 #3, #7, #13

reports/                       # Reportes generados
├── report.html
├── allure-results/
└── allure-report/

screenshots/                   # Capturas de evidencia
logs/                         # Logs detallados
```

## 🔧 Configuración Avanzada

### Variables de Entorno

```bash
# Configurar URL base
export TEST_BASE_URL=http://localhost:8000

# Modo headless
export HEADLESS=true

# Velocidad de ejecución
export SLOW_MO=500

# Resolución de pantalla
export VIEWPORT_WIDTH=1920
export VIEWPORT_HEIGHT=1080
```

### Configuración de Navegador

El framework usa **Playwright** con las siguientes características:

- **Navegador**: Chromium (configurable)
- **Responsive**: Múltiples resoluciones
- **Paralelo**: Ejecución en paralelo
- **Screenshots**: Capturas automáticas en fallos
- **Video**: Grabación de pruebas (opcional)

## Reportes

### Reporte HTML

Después de cada ejecución se genera un reporte HTML completo en `reports/report.html` que incluye:

-  Estado de cada prueba
-  Estadísticas generales
-  Screenshots de fallos
-  Tiempos de ejecución
-  Logs detallados

### Reporte Allure (Opcional)

Para reportes más avanzados con Allure:

```bash
# Instalar Allure
npm install -g allure-commandline

# Generar reporte
allure generate reports/allure-results -o reports/allure-report --clean
allure open reports/allure-report
```

## Debugging y Troubleshooting

### Problemas Comunes

1. **Usuario no encontrado**: Verificar que los usuarios de prueba existan
2. **Elemento no encontrado**: Revisar selectores CSS en las páginas
3. **Timeout**: Aumentar timeouts en `conftest.py`
4. **Servidor no responde**: Verificar que Django esté ejecutándose

### Modo Debug

Para ejecutar en modo debug con navegador visible:

```bash
export HEADLESS=false
export SLOW_MO=2000
python run_tests.py
```

## Integración CI/CD

### GitHub Actions

```yaml
name: Automated Testing
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Python
        uses: actions/setup-python@v2
        with:
          python-version: 3.9
      - name: Install dependencies
        run: |
          pip install -r requirements-testing.txt
          playwright install chromium
      - name: Run tests
        run: python run_tests.py
```

## Contribuir

Para agregar nuevas pruebas:

1. Crear nuevo archivo en `tests/`
2. Usar Page Object Model en `tests/pages/`
3. Seguir convenciones de naming
4. Agregar documentación
5. Incluir screenshots de evidencia

---

**Desarrollado para validar la funcionalidad de reprogramación inteligente de entregas** 🚀
