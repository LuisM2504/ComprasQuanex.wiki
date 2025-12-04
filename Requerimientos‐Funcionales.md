### Requerimientos Funcionales – Sistema de Compras Quanex Ciudad Juárez

Este documento describe todos los **Requerimientos Funcionales (RF)** del sistema de Compras, organizados de acuerdo con los módulos definidos en la arquitectura del proyecto.  
Los requerimientos provienen del análisis realizado con el personal del área de Compras y del estudio de los procesos actuales documentados en las Fases 2 y 3 del proyecto.

---

## 1. Gestión de Usuarios y Seguridad

| ID | Nombre | Descripción |
|----|--------|-------------|
| **RF-01** | Registro de usuarios | El sistema debe permitir registrar usuarios con nombre, correo, rol y credenciales. |
| **RF-02** | Autenticación | Validación de usuario y contraseña para acceso al sistema. |
| **RF-03** | Gestión de roles | Asignación de roles: Requisitor, Aprobador, Comprador, Admin IT. |
| **RF-04** | Control de acceso | Restringir acceso a pantallas y acciones según rol asignado. |

---

## 2. Catálogo de Proveedores

| ID | Nombre | Descripción |
|----|--------|-------------|
| **RF-05** | Carga de proveedores | Cargar el catálogo actual de proveedores desde archivo CSV/Excel. |
| **RF-06** | Gestión de proveedores | Alta, baja y modificación de proveedores. |
| **RF-07** | Datos de proveedor | Almacenar datos fiscales, contacto, opinión SAT, condiciones de pago. |
| **RF-08** | Consulta de proveedores | Búsqueda y filtrado por nombre, RFC, estatus. |

---

## 3. Gestión de Solicitudes de Cotización

| ID | Nombre | Descripción |
|----|--------|-------------|
| **RF-09** | Crear solicitud de cotización | Registrar solicitudes con descripción, cantidades, fecha requerida y artículos múltiples. |
| **RF-10** | Seleccionar proveedores | Permitir elegir uno o varios proveedores del catálogo. |
| **RF-11** | Folio de solicitud | Generar un folio único para cada solicitud. |
| **RF-12** | Envío de solicitud | Enviar la solicitud vía correo electrónico a los proveedores seleccionados. |
| **RF-13** | Consultar solicitudes | Consultar solicitudes con filtros diversos. |

---

## 4. Gestión de Requisiciones

| ID | Nombre | Descripción |
|----|--------|-------------|
| **RF-14** | Generar requisición | Generar requisición a partir de solicitud o cotización. |
| **RF-15** | Folio de requisición | Generar un folio único para requisiciones. |
| **RF-16** | Estados de requisición | Manejar estados: borrador, enviada, aprobada, rechazada, cerrada. |
| **RF-17** | Consultar requisiciones | Filtros por folio, estado, fechas, proveedor, requisitor. |

---

## 5. Gestión del Flujo de Aprobaciones

| ID | Nombre | Descripción |
|----|--------|-------------|
| **RF-18** | Configurar niveles de aprobación | Admin IT define reglas por monto y área. |
| **RF-19** | Envío automático a aprobación | El sistema determina aprobadores según reglas configuradas. |
| **RF-20** | Notificación a aprobadores | Envío de correo/notificación interna con detalles de la requisición. |
| **RF-21** | Acción de aprobación/rechazo | Los aprobadores pueden aprobar o rechazar requisiciones. |
| **RF-22** | Historial de aprobación | Registrar cada paso: fecha, usuario, acción, comentarios. |
| **RF-23** | Notificación al requisitor | Enviar notificación cuando la requisición cambia de estado. |

---

## 6. Reportes y Auditoría

| ID | Nombre | Descripción |
|----|--------|-------------|
| **RF-24** | Reporte de solicitudes | Filtros por proveedor, estado, usuario, fecha. Exportable a CSV. |
| **RF-25** | Reporte de requisiciones | Filtros por estado, aprobador, fechas, proveedor. |
| **RF-26** | Bitácora de actividades | Registrar acciones clave (login, cambios, aprobaciones, creación). |
| **RF-27** | Catálogos básicos | Gestión de catálogos como tipos de compra, centros de costo, etc. |

---

## 7. Dependencias entre Requerimientos

Las dependencias permiten determinar el orden lógico de implementación:

- **RF-01 → RF-02 → RF-03 → RF-04**  
  (Primero seguridad, luego roles y acceso)
- **RF-05 → RF-06 → RF-07 → RF-08**  
  (Proveedores dependen del catálogo cargado)
- **RF-09 → RF-10 → RF-11 → RF-12 → RF-13**
- **RF-14 → RF-15 → RF-16 → RF-17**
- **RF-18 → RF-19 → RF-20 → RF-21 → RF-22 → RF-23**

---

## 8. Priorización

La empresa determinó que los módulos críticos para operación inicial son:

- Gestión de Usuarios (Alta)
- Proveedores (Alta)
- Cotizaciones (Alta)
- Requisiciones (Alta)
- Flujo de Aprobaciones (Alta)
- Auditoría (Alta)
- Reportes (Media/Baja)

---

## 9. Conclusiones

Los requerimientos funcionales definidos permiten cubrir el ciclo completo del proceso de compras dentro de Quanex Ciudad Juárez.  
La modularidad facilita la implementación por etapas (BETA → GA) y habilita capacidad futura para integrar dashboards, API REST y versión móvil.

Este documento servirá como referencia base para diseño, desarrollo, pruebas e implementación final del sistema.

