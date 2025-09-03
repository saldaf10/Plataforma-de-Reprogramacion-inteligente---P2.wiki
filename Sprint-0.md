# Proyecto: Plataforma de Reprogramación Inteligente (PRI)

## 📌 Sección 1. Generalidades del Proyecto

### 📝 Descripción del problema y su solución software

**Problema:**
El 12% de las entregas diarias (**1.800 de 15.000**) fallan en el primer intento por:
- Dirección incorrecta.
- Ausencia del destinatario.
- Falta de coordinación.  

Esto genera:
- **Reprocesos costosos:** ~180M COP/mes.  
- **Mala experiencia de cliente:** +600 llamadas diarias al call center.  

**Solución propuesta:**
Desarrollar una **Plataforma de Reprogramación Inteligente (PRI)** como aplicación web y móvil:

- Reprogramación de entregas en línea.  
- Notificación en tiempo real al cliente sobre el fallo.  
- Captura de evidencias del repartidor (fotos, notas, notificación directa al cliente).  
- Dashboard para logística con rutas optimizadas y estadísticas.  
- Integración con canales de notificación (SMS, WhatsApp).  

---

### 👥 Personas y roles del proyecto

| Integrante        | Correo Institucional      | Rol              |
|-------------------|---------------------------|------------------|
| Juan Villa        | jjvillas@eafit.edu.co     | Scrum Master     |
| Camilo Soto       | cesotor@eafit.edu.co      | Product Owner    |
| Jacobo Restrepo   | jrestrep32@eafit.edu.co   | Backend Developer|
| Pedro Saldarriaga | psaldarrif@eafit.edu.co   | Frontend Developer |
| Juan Villa        | jjvillas@eafit.edu.co     | QA Tester        |

---

### 🎯 Público objetivo y contexto

**Usuarios principales:**
- **Clientes finales:** Personas que reciben paquetes.  
- **Repartidores:** 300+ transportistas.  
- **Coordinadores logísticos:** Gestionan rutas y reintentos.  
- **Atención al cliente:** Operadores de call center.  

**Sistemas que interactúan:**
- **Core logístico** (existente, no modificable).  
- **Canales de comunicación** (SMS, WhatsApp, email).  
- **API de mapas (Google Maps)** para validación de direcciones.  

### **Público objetivo y contexto**

**Usuarios principales:**

- **Clientes finales:** Personas que reciben paquetes.
- **Repartidores:** 300+ transportistas.
- **Coordinadores logísticos:** Gestionan rutas y reintentos.
- **Atención al cliente:** Operadores de call center.

**Sistemas que interactúan:**

- **Core logístico** (existente, no modificable).
- **Canales de comunicación** (SMS, WhatsApp, email).
- **API de mapas (Google Maps)** para validación de direcciones.

**Diagrama de usabilidad:**

<img width="1879" height="667" alt="image" src="https://github.com/user-attachments/assets/df80bd4c-df53-489f-8753-bf96490b5667" />

---

### **Descripción del proceso de interacción**

- **Cliente:** Recibe notificación -> Reprograma en portal web/app -> Confirma fecha/hora.
- **Repartidor:** Marca fallo con motivo/evidencia -> Visualiza reprogramaciones en su ruta.
- **Coordinador:** Supervisa entregas y ajusta rutas según reprogramaciones.
- **Atención al cliente:** Consulta estado y reprogramaciones sin llamar al repartidor.
<img width="803" height="843" alt="image" src="https://github.com/user-attachments/assets/c7623471-d5c1-4a80-9c29-58c480cba589" />

---
### **Glosario de términos**

- **Última milla:** Etapa final del proceso logístico en la que un paquete es entregado al cliente final, generalmente desde un centro de distribución o punto de consolidación hasta su destino.
- **Entrega fallida:** Situación en la que el repartidor no logra completar la entrega por ausencia del destinatario, dirección incorrecta o problemas de coordinación.
- **Reprogramación de entrega:** Proceso mediante el cual un cliente puede seleccionar una nueva fecha, hora o dirección para recibir un paquete que no pudo ser entregado en el primer intento.
- **Reintento de entrega:** Segundo o posteriores intentos que realiza un repartidor para entregar un paquete tras un fallo inicial.
- **PRI (Plataforma de Reprogramación Inteligente):** Solución web y móvil complementaria al sistema logístico core, que permite notificar al cliente sobre fallos de entrega, gestionar reprogramaciones, capturar evidencias y optimizar rutas de reintentos.
- **NPS (Net Promoter Score):** Indicador de satisfacción del cliente que mide la probabilidad de que recomiende el servicio a otros, en una escala de -100 a +100.
- **SLA (Service Level Agreement):** Acuerdo de nivel de servicio que define tiempos y condiciones bajo los cuales deben completarse las entregas para cumplir compromisos con clientes corporativos.
- **Dashboard:** Panel de control donde los coordinadores logísticos pueden monitorear métricas clave, como entregas fallidas, tiempos de reprogramación, rutas optimizadas y satisfacción del cliente.
- **Evidencia de entrega:** Fotografías, notas o registros que el repartidor carga en el sistema para justificar un fallo o confirmar una entrega.
- **Core logístico:** Sistema central de gestión de la empresa de transporte que maneja la asignación de rutas, órdenes y registros, y que no puede ser modificado.
- **API (Application Programming Interface):** Conjunto de interfaces que permiten que la PRI se comunique con el sistema logístico core y servicios externos (como SMS, WhatsApp o Google Maps).
- **Validación de direcciones:** Proceso automático mediante servicios como Google Maps para verificar que la dirección de entrega es correcta y optimizar la ruta del repartidor.
- **Canal de notificación:** Medio por el cual se informa al cliente de un fallo en la entrega o confirmación de reprogramación (puede ser SMS, correo o WhatsApp).
- **KPIs (Key Performance Indicators):** Indicadores de rendimiento utilizados para medir el éxito del sistema, como reducción de reprocesos, mejora en NPS y disminución de costos operativos.

---

## **Sección 2. Determinación de necesidades, Preguntar al profesor**

### **Requisitos Funcionales**

**Principales:**

1. Notificar automáticamente al cliente en caso de fallo.
2. Reprogramación de entrega vía app o web.
3. Captura de evidencias (foto, nota).
4. Dashboard con métricas en tiempo real.
5. Integración con API del sistema core.
6. Canal de chat para soporte.
7. Diferenciar la razón por la cual no se entrega el pedido.

**Acción pendiente:** Documentar la **elicitación** (entrevistas rápidas con roles: repartidores, clientes, atención al cliente).

---

### **Exploración de antecedentes**

1. **99Minutos:** https://99minutos.com/ – Foco en e-commerce rápido. No ofrece canal de reprogramación inmediata.
2. **Rappi Entregas:** https://rappi.com/ – Repartos inmediatos pero sin optimización de reintentos.
3. **Envía:** https://envia.co/ – Sistema de tracking pero sin dashboard para causas de fallo.

**Diferenciador de PRI:** canal automático de reprogramación + trazabilidad con evidencia.

---

## **Sección 3. User Story Mapping y Backlog del Producto**

<html>
<body>
<!--StartFragment--><h3><strong>Story Mapping</strong></h3>
<ul>
<li>
<p><strong>Épicas:</strong></p>
<ul>
<li>Registro y autenticación.</li>
<li>Notificaciones.</li>
<li>Reprogramación.</li>
<li>Dashboard logístico.</li>
<li>Captura de evidencias.</li>
</ul>
<p><strong>Acción pendiente:</strong> Crear mapa en Miro o Canva.</p>

Épica: | Notificaciones automáticas | Reprogramación del cliente | Captura de fallo por parte del repartidor | Dashboard operativo | Servicio al cliente y trazabilidad
-- | -- | -- | -- | -- | --
Objetivo: | Informar rápidamente al cliente sobre una entrega fallida y facilitar su reprogramación. | Permitir al cliente gestionar su nueva entrega de forma autónoma y eficiente. | Registrar y justificar adecuadamente los intentos fallidos de entrega. | Brindar a los coordinadores una vista centralizada para tomar decisiones eficientes. | Permitir una atención más eficiente y centralizada, y cumplir con requisitos de control.
Historias de usuario: | 1. Como cliente, quiero recibir una notificación inmediata cuando mi entrega falle. | 4. Como cliente, quiero poder elegir la fecha y hora para la nueva entrega. | 8. Como repartidor, quiero marcar la entrega como fallida con un motivo específico. | 11. Como coordinador, quiero ver un panel con todas las entregas fallidas del día. | 15. Como agente de servicio al cliente, quiero consultar el historial de entrega de un pedido.
  | 2. Como cliente, quiero que la notificación incluya un enlace directo al portal de reprogramación. | 5. Como cliente, quiero poder modificar mi dirección de entrega. | 9. Como repartidor, quiero subir una foto como evidencia. | 12. Como coordinador, quiero analizar los motivos más frecuentes de fallas. | 16. Como agente, quiero saber si ya se reprogramó la entrega.
  | 3. Como repartidor, quiero recibir una confirmación cuando el cliente reprograme. | 6. Como cliente, quiero ver el estado actualizado de mi reprogramación. | 10. Como repartidor, quiero agregar una nota sobre el intento. | 13. Como coordinador, quiero reordenar entregas según ubicación. | 17. Como agente, quiero ver el motivo y la evidencia de la entrega fallida.
  |   | 7. Como cliente, quiero poder dejar una nota para el repartidor. |   | 14. Como coordinador, quiero generar reportes con indicadores clave. | 18. Como administrador, quiero gestionar los usuarios internos del sistema.
  |   |   |   |   | 19. Como administrador, quiero que todos los registros queden guardados para trazabilidad.
  |   |   |   |   | 20. Como administrador, quiero definir los horarios disponibles para entrega según zona.


</li>
</ul>
<h1>Épicas del Backlog</h1>
<h2><strong>Backlog inicial (ejemplo de historias):</strong></h2>
<ul>
<li>
<p><strong>Notificaciones</strong></p>
</li>
<li>
<p>Reprogramación de Entregas</p>
</li>
<li>
<p>Captura de Evidencias</p>
</li>
<li>
<p>Dashboard Logístico</p>
</li>
<li>
<p>Gestión de Usuarios y Seguridad</p>
</li>
</ul>
<p><a href="https://www.notion.so/Backlog-23ecfe5abc70807fa438d5d412af96e6?pvs=21"><strong>Backlog</strong> </a></p>
<!-- notionvc: 3bf5ddf2-becc-49a7-b74d-bb241fe0f156 --><!--EndFragment-->
</body>
</html>### **Story Mapping**

- **Épicas:**
    - Registro y autenticación.
    - Notificaciones.
    - Reprogramación.
    - Dashboard logístico.
    - Captura de evidencias.
    
    **Acción pendiente:** Crear mapa en Miro o Canva.
    
    | Épica: | Notificaciones automáticas | Reprogramación del cliente | Captura de fallo por parte del repartidor | Dashboard operativo | Servicio al cliente y trazabilidad |
    | --- | --- | --- | --- | --- | --- |
    | Objetivo: | Informar rápidamente al cliente sobre una entrega fallida y facilitar su reprogramación. | Permitir al cliente gestionar su nueva entrega de forma autónoma y eficiente. | Registrar y justificar adecuadamente los intentos fallidos de entrega. | Brindar a los coordinadores una vista centralizada para tomar decisiones eficientes. | Permitir una atención más eficiente y centralizada, y cumplir con requisitos de control. |
    | Historias de usuario: | 1. Como cliente, quiero recibir una notificación inmediata cuando mi entrega falle. | 4. Como cliente, quiero poder elegir la fecha y hora para la nueva entrega. | 8. Como repartidor, quiero marcar la entrega como fallida con un motivo específico. | 11. Como coordinador, quiero ver un panel con todas las entregas fallidas del día. | 15. Como agente de servicio al cliente, quiero consultar el historial de entrega de un pedido. |
    |  | 2. Como cliente, quiero que la notificación incluya un enlace directo al portal de reprogramación. | 5. Como cliente, quiero poder modificar mi dirección de entrega. | 9. Como repartidor, quiero subir una foto como evidencia. | 12. Como coordinador, quiero analizar los motivos más frecuentes de fallas. | 16. Como agente, quiero saber si ya se reprogramó la entrega. |
    |  | 3. Como repartidor, quiero recibir una confirmación cuando el cliente reprograme. | 6. Como cliente, quiero ver el estado actualizado de mi reprogramación. | 10. Como repartidor, quiero agregar una nota sobre el intento. | 13. Como coordinador, quiero reordenar entregas según ubicación. | 17. Como agente, quiero ver el motivo y la evidencia de la entrega fallida. |
    |  |  | 7. Como cliente, quiero poder dejar una nota para el repartidor. |  | 14. Como coordinador, quiero generar reportes con indicadores clave. | 18. Como administrador, quiero gestionar los usuarios internos del sistema. |
    |  |  |  |  |  | 19. Como administrador, quiero que todos los registros queden guardados para trazabilidad. |
    |  |  |  |  |  | 20. Como administrador, quiero definir los horarios disponibles para entrega según zona. |

# Épicas del Backlog



- **Notificaciones**
- Reprogramación de Entregas

- Captura de Evidencias
- Dashboard Logístico

- Gestión de Usuarios y Seguridad

## **Sección 4. Diseño de la Arquitectura**

### ALCANCE DEL MVP

El MVP permitirá resolver los reprocesos por entregas fallidas, sin necesidad de modificar el sistema core logístico existente. Por tanto, el alcance incluye:

- Notificación automática al cliente cuando falle una entrega (SMS con enlace único).
- Portal web simple donde el cliente puede reprogramar su entrega fallida.
- Registro del motivo de falla por parte del repartidor (incluye evidencia fotográfica o nota).
- Panel básico para coordinadores logísticos, mostrando entregas pendientes de reprogramar y su causa.
- API REST básica para exponer datos al sistema actual y consumir eventos de fallos desde este.
- No incluye IA, optimización de rutas, ni versión móvil nativa.

---

### DIMENSIONES DEL SISTEMA Y REQUISITOS NO FUNCIONALES

**Volumen y Carga esperada**

- Entregas diarias: 15.000
- Fallas de entrega: ~12% = 1.800 diarias
- Reintentos gestionados por PRI: entre 1.000 y 2.000 al día
- Usuarios concurrentes esperados:
    - Clientes reprogramando: hasta 100 simultáneos en picos
    - Coordinadores accediendo al panel: 5–10 simultáneos
- Peticiones estimadas al backend: 10–30 por segundo en momentos pico

**Requisitos no funcionales**

- Disponibilidad: 99.5% (monitoreo básico con logs en Django admin).
- Escalabilidad: Horizontal sobre contenedores Docker (si se migra más adelante).
- Seguridad:
    - Autenticación por código vía SMS (Twilio)
    - Validación de enlaces únicos para reprogramar
    - Protección contra peticiones maliciosas (CSRF, rate-limiting)
- Usabilidad:
    - Interfaz web clara, accesible desde cualquier navegador móvil o PC.
    - Formularios simples, botones visibles, tiempo de carga < 2s.
- Accesibilidad:
    - Compatible con lectores de pantalla (uso semántico de HTML).
    - Texto legible, contraste adecuado, navegación sin mouse.
- Trazabilidad:
    - Cada reintento genera un registro con fecha, usuario, causa y evidencia.
- Backup:
    - Copias diarias de base de datos SQLite (automático durante desarrollo).

---

### MODELADO DEL DOMINIO

Entidades principales del negocio y sistema:

- Entrega
    - id_entrega, dirección, fecha_estimada, estado, cliente_id
- Reprogramación
    - id_reprog, entrega_id, nueva_fecha, causa, timestamp
- Usuario
    - id_usuario, nombre, tipo (cliente, coordinador), teléfono
- Evidencia
    - id_evidencia, entrega_id, foto_url, comentario, timestamp
- Evento
    - id_evento, tipo (fallo, reprogramación, entrega_exitosa), fecha, usuario_id

**Diagrama entidad relación**

<img width="2000" height="426" alt="image" src="https://github.com/user-attachments/assets/c7960dd8-4a8f-4204-ad43-e549a34fa260" />

---

### DESCRIPCIÓN DE COMPONENTES DEL SISTEMA

El sistema está compuesto por los siguientes módulos:

- Frontend Web (HTML, CSS, JavaScript)
    - Interfaz de reprogramación para el cliente
    - Formulario para adjuntar evidencia del repartidor
    - Dashboard simple con tabla para coordinadores
    - Consumirá endpoints Django REST API
- Backend (Django)
    - API REST con Django REST Framework para exponer y recibir eventos
    - Lógica para crear reprogramaciones, notificar, y guardar evidencia
    - Seguridad con autenticación básica o tokens por enlace
- Base de datos (SQLite)
    - Entidades: entregas, usuarios, reprogramaciones, evidencias, eventos
    - Para desarrollo local y pruebas; migrable a PostgreSQL en producción
- Integraciones
    - Twilio: envío de SMS con enlaces seguros para reprogramación
    - Google Maps API: validación opcional de dirección ingresada
- Admin Panel (Django Admin)
    - Para monitorear registros, revisar logs, exportar datos

---

### DIAGRAMA DE COMPONENTES DEL SISTEMA

<img width="708" height="397" alt="image" src="https://github.com/user-attachments/assets/5872d4d9-b947-47b4-b523-1e4a676799ca" />

---

### JUSTIFICACIÓN DEL DISEÑO PROPUESTO

El diseño propuesto está pensado para lograr una solución viable, rápida de construir y de fácil integración al sistema core actual sin modificarlo.

- Django es ideal para construir el backend con APIs REST y un panel de administración.
- SQLite permite rapidez en desarrollo y pruebas locales, siendo fácilmente migrable a PostgreSQL.
- HTML, CSS y JS en frontend permiten compatibilidad máxima con navegadores sin complicar el desarrollo.
- Twilio y Google Maps permiten resolver desde el primer día la notificación al cliente y la validación de ubicación.
- La arquitectura basada en componentes desacoplados (frontend, backend, integraciones) permitirá escalar individualmente cada módulo en el futuro.

La prioridad del sistema es la usabilidad, trazabilidad y reducción del reproceso. Por ello, la solución evita complejidad innecesaria en esta primera fase y se concentra en resolver de raíz el cuello de botella de las entregas fallidas.

---

## **Sección 5. Diseño de Interfaces**

- **Prototipo:** Diseñar pruebas en codigo
- **Prueba de prototipo:** Presentar mockup a un usuario real para feedback.