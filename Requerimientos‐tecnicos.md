# Requerimientos Técnicos – Sistema de Compras Quanex

Este documento describe los requerimientos técnicos necesarios para instalar, ejecutar y mantener el Sistema de Compras desarrollado para Quanex Ciudad Juárez. Incluye infraestructura mínima, paquetes adicionales, versiones de software y consideraciones técnicas recomendadas.

---

# 1. Servidores de aplicación y web

El sistema es una aplicación Java basada en Servlets/JSP con arquitectura MVC. Requiere un contenedor de aplicaciones compatible.

## 1.1 Servidores soportados

### Apache Tomcat  
- Versión recomendada: **9.0.x** o **10.1.x**  
- Tipo: Contenedor de Servlets (Jakarta EE Web Profile)  
- Uso: Desarrollo, pruebas y producción  

### Eclipse GlassFish  
- Versión recomendada: **6.x o 7.x**  
- Tipo: Servidor de aplicaciones completo (Jakarta EE Full Profile)  
- Uso: Ambientes corporativos que necesitan más componentes Java EE

### 1.2 Requerimientos mínimos del servidor

| Recurso | Desarrollo | Producción |
|--------|------------|------------|
| CPU | 2 núcleos | 4+ núcleos |
| RAM | 4 GB | 8–16 GB |
| Disco | 10 GB libres | 50 GB (respaldos, logs, despliegues) |
| OS | Windows 10/11 o Linux | Windows Server / Linux (Ubuntu/CentOS) |

---

# 2. Base de datos

El sistema requiere un motor relacional (RDBMS).

## 2.1 Motores soportados

### MySQL  
- Versión recomendada: **8.0.x**
- Conector: `mysql-connector-j`

### MariaDB (compatible)
- Versión recomendada: **10.5+**

### 2.2 Requerimientos mínimos del servidor de BD

- CPU: 2 núcleos (producción: 4+)  
- RAM: 4 GB (producción: 8+ GB)  
- Almacenamiento seguro con respaldos automáticos  
- Configurar usuario dedicado para la aplicación  
- Puerto estándar: **3306**

---

# 3. Versiones de software requeridas

El proyecto utiliza Java con Maven y un servidor de aplicaciones.

| Componente | Versión Requerida | Comentario |
|-----------|-------------------|------------|
| **Java JDK** | **17 LTS** | Requerido para compilación y ejecución |
| **Maven** | **3.8+ o 3.9+** | Para manejo de dependencias y build |
| **Git** | 2.x | Control de versiones |
| **MySQL** | 8.x | Motor de BD |
| **Tomcat** | 9.x / 10.x | Contenedor Servlet recomendado |
| **GlassFish** | 6 o 7 | Alternativa para Jakarta EE |

---

# 4. Paquetes adicionales necesarios

### 4.1 Dependencias Java (via Maven)

Estas son las dependencias mínimas recomendadas:

#### JDBC – MySQL Connector  
Permite conexión a la BD.


