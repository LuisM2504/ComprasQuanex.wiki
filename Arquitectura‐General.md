**### Arquitectura General del Sistema de Compras – Quanex Ciudad Juárez**
La arquitectura del Sistema de Compras de Quanex Ciudad Juárez se diseñó bajo un enfoque modular, seguro y escalable, basado en el patrón MVC (Modelo–Vista–Controlador). Este diseño permite una separación clara de responsabilidades, facilita el mantenimiento y habilita la evolución continua del sistema.
## 1. Visión Arquitectónica General
El sistema está compuesto por cuatro capas principales:
1.	Capa de Presentación (Frontend)
2.	Capa de Controladores (MVC/Servlets)
3.	Capa de Servicios y Lógica de Negocio
4.	Capa de Persistencia y Base de Datos
5.	Servicios Adicionales (Correo, Auditoría, Seguridad)
Flujo básico:
Usuario → Vistas JSP → Controladores MVC → Servicios → DAO → Base de Datos  
↑                                  ↓  
Auditoría                         Notificaciones
## 2. Arquitectura Lógica del Sistema
# 2.1 Capa de Presentación (JSP/HTML5)
Responsable de la interacción con el usuario.
Incluye:
⦁	Inicio de sesión
⦁	Gestión de proveedores
⦁	Solicitudes de cotización
⦁	Requisiciones
⦁	Aprobaciones
⦁	Reportes y bitácoras
# 2.2 Capa de Controladores (Servlets/MVC)
Reciben solicitudes y dirigen el flujo.
Ejemplos:
⦁	AuthController
⦁	ProveedorController
⦁	CotizacionController
⦁	RequisicionController
⦁	AprobacionController
⦁	ReporteController
# 2.3 Capa de Servicios (Lógica de negocio)
Responsabilidades:
⦁	Generación de folios
⦁	Validación de reglas
⦁	Manejo de flujos de aprobación
⦁	Envío de correo
⦁	Registro en bitácora
⦁	Ensamblaje de reportes
# 2.4 Capa de Persistencia (DAO)
Operaciones:
⦁	Inserciones, consultas y actualizaciones
⦁	Manejo de transacciones
⦁	SQL parametrizado
⦁	Pool de conexiones
# 2.5 Servicios Adicionales
Correo: notificaciones a proveedores, aprobadores y requisitores.  
Auditoría: registra acciones clave.  
Seguridad: autenticación, autorización y sesiones.
## 3. Arquitectura de Base de Datos
Tablas principales:
⦁	Usuarios
⦁	Roles
⦁	Usuarios_Roles
⦁	Proveedores
⦁	SolicitudesCotizaciones / DetalleCotizaciones
⦁	Requisiciones / DetalleRequisiciones
⦁	Aprobaciones
⦁	Bitacora
Características:
⦁	Llaves primarias y foráneas
⦁	Índices optimizados
⦁	Borrado lógico en módulos sensibles
## 4. Arquitectura Física / Infraestructura
Compatible con:
⦁	Apache Tomcat
⦁	Eclipse GlassFish
Tecnologías:
⦁	Java 17+
⦁	JSP
⦁	Servlets
⦁	JDBC
⦁	Maven
Repositorios:
⦁	GitHub
⦁	Ramas: master, develop, feature/TXX
## 5. Integración Continua
Se recomienda Drone CI.
Pipeline:
1.	Compilación Maven
2.	Pruebas JUnit
3.	Análisis estático
4.	Build
5.	Deploy opcional
## 6. Flujo General de Datos
1.	Generación de solicitud
2.	Selección de proveedores
3.	Generación de requisición
4.	Flujo de aprobación
5.	Notificación
6.	Registro en bitácora
## 7. Principios de Diseño
⦁	Separación de responsabilidades
⦁	Seguridad basada en roles
⦁	Módulos independientes
⦁	Auditoría completa
⦁	Escalabilidad
⦁	Trazabilidad end-to-end
⦁	Extensible a ERP y móviles
## 8. Escalabilidad y Futuras Mejoras
Incluye:
⦁	Dashboards
⦁	API REST
⦁	Versión móvil
⦁	Optimización avanzada