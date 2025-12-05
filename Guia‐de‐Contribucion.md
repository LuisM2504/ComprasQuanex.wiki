# Guía de Contribución – Sistema de Compras Quanex

Este documento describe el proceso completo para contribuir al repositorio oficial: clonar el código, crear una rama, enviar un Pull Request y realizar el merge.

---

# 1. Clonar el repositorio

Para obtener una copia local del proyecto:

```bash
git clone https://github.com/USUARIO/ComprasQuanex.git
cd ComprasQuanex
```

Reemplaza `USUARIO` con el propietario real del repositorio en GitHub.

---

# 2. Crear un nuevo branch

Antes de trabajar en una mejora, corrección o documentación, crea una nueva rama a partir de `develop`.

## 2.1 Asegurarte de estar actualizado

```bash
git checkout develop
git pull origin develop
```

## 2.2 Crear el branch

```bash
git checkout -b feature/nombre-de-la-tarea
```

Ejemplos:

- `feature/agregar-modulo-cotizaciones`
- `bugfix/corregir-reporte-proveedores`
- `docs/manual-instalacion`

---

# 3. Realizar cambios y registrar commits

## 3.1 Agregar archivos modificados

```bash
git add .
```

## 3.2 Registrar un commit con un mensaje claro

```bash
git commit -m "Descripción clara del cambio"
```

Ejemplos:

- "Agrega validación de RFC para proveedores"
- "Corrige error en flujo de aprobaciones"
- "Documentación: se agrega guía de instalación"

---

# 4. Subir la rama al repositorio remoto

```bash
git push origin feature/nombre-de-la-tarea
```

Esto creará la rama en GitHub.

---

# 5. Crear un Pull Request (PR)

1. Entrar al repositorio en GitHub.
2. Abrir la pestaña **Pull Requests**.
3. Seleccionar **New Pull Request**.
4. En **base**, elegir `develop`.
5. En **compare**, seleccionar tu rama: `feature/nombre-de-la-tarea`.
6. Completar título y descripción:
   - Qué se hizo
   - Por qué se hizo
   - Evidencias (opcional)
7. Enviar Pull Request.

---

# 6. Revisión del Pull Request

Un administrador revisará tu PR:

- Si está correcto → se aprueba.
- Si necesita ajustes → GitHub mostrará comentarios.

Para aplicar ajustes:

```bash
git add .
git commit -m "Ajustes solicitados en revisión"
git push origin feature/nombre-de-la-tarea
```

---

# 7. Merge del Pull Request

## Si NO tienes permisos de merge:
Debes esperar a que el administrador lo realice.

## Si SÍ tienes permisos:

1. Abrir el Pull Request.
2. Seleccionar **Merge Pull Request**.
3. Confirmar.

---

# 8. Eliminar ramas (opcional pero recomendado)

## 8.1 Eliminar rama remota

```bash
git push origin --delete feature/nombre-de-la-tarea
```

## 8.2 Eliminar rama local

```bash
git branch -d feature/nombre-de-la-tarea
```

---

# 9. Flujo resumido

```
1. git clone
2. git checkout develop
3. git pull origin develop
4. git checkout -b feature/nombre
5. git add .
6. git commit -m "mensaje"
7. git push origin feature/nombre
8. Crear Pull Request
9. Esperar revisión
10. Merge → develop
11. Borrar rama
```

---

# 10. Buenas prácticas

- Mantener ramas pequeñas y enfocadas.
- Mensajes de commit descriptivos.
- No subir target/, logs o archivos compilados.
- Mantener actualizada la rama con develop.
- Verificar que compile antes de subir.
- Añadir documentación cuando aplique.

---

# Gracias por contribuir

Tu participación mejora el Sistema de Compras Quanex. Para dudas, contacta al administrador del repositorio.


# 2. Clonar el repositorio

Para obtener el código fuente en tu máquina local:

```bash
git clone https://github.com/USUARIO/ComprasQuanex.git
cd ComprasQuanex
