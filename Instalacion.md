# ⚙️ Instalación – Sistema de Compras Quanex

Este documento explica cómo instalar el ambiente de desarrollo, cómo ejecutar pruebas manuales y cómo desplegar la solución en un ambiente local o en la nube (como Heroku o servicios equivalentes).

---

# 3.1 Instalación del ambiente de desarrollo

A continuación se describen los pasos necesarios para preparar un entorno funcional para desarrollar, compilar y ejecutar el Sistema de Compras Quanex.

---

## ✔ 1. Instalar herramientas base

Se requieren las siguientes herramientas:

| Herramienta | Versión recomendada |
|-------------|----------------------|
| **Java JDK** | 17 LTS |
| **Maven** | 3.8+ |
| **Git** | 2.x |
| **MySQL** | 8.0.x |
| **Servidor de Aplicaciones** | Tomcat 9/10 o GlassFish 6/7 |
| **IDE** | NetBeans / IntelliJ IDEA / Eclipse |

Verificar instalación:

```bash
java -version
mvn -version
git --version
