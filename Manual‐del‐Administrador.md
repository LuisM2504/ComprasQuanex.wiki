# Manual del Administrador – Sistema de Compras Quanex

Este manual está dirigido al perfil **Admin IT**, responsable de la configuración, administración, mantenimiento y operación técnica del Sistema de Compras.

---

# 1. Gestión de usuarios

## 1.1 Crear nuevo usuario

1. Ir al menú **Administración → Usuarios**.
2. Presionar **Nuevo Usuario**.
3. Capturar:
   - Nombre
   - Correo
   - Nombre de usuario
   - Rol(es)
4. Guardar.

## 1.2 Asignar roles

Roles disponibles:

- **Requisitor**
- **Aprobador**
- **Comprador**
- **Admin IT**

Un usuario puede tener más de un rol.

## 1.3 Modificar usuarios

Se permite:

- Activar / desactivar cuentas  
- Cambiar roles  
- Restablecer contraseña  

---

# 2. Configuración del flujo de aprobaciones

Ir a **Administración → Aprobaciones**.

Configurable por:

- Monto mínimo / máximo
- Área / departamento
- Nivel jerárquico

Ejemplo de regla:

| Monto | Aprobador |
|-------|-----------|
| 0 – 10,000 | Supervisor |
| 10,001 – 50,000 | Gerente |
| > 50,000 | Dirección |

---

# 3. Configuración del servidor de correo

El sistema utiliza correo para:

- Enviar solicitudes a proveedores
- Notificar aprobadores
- Notificar requisitores

Parámetros:

- SMTP Host  
- Puerto  
- Usuario  
- Contraseña  
- Encriptación (TLS/SSL)

Ejemplo:

