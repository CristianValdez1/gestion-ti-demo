# 🖥️ Gestión de equipos TI y tickets de soporte

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

Sistema web para que el área de informática de una institución **controle sus equipos tecnológicos**: qué equipos hay, a quién se le asignó cada uno, su mantenimiento y los tickets de soporte.

> *Web system for an IT department: hardware inventory, assignment to staff, maintenance history and support tickets.*

**[▶ Probar la demo](https://gestion-ti-demo.netlify.app/)**: panel, inventario y tickets con datos ficticios.

> ℹ️ Este repositorio es una **muestra pública**. El código completo es privado porque se hizo para una institución.

---

## ✨ Qué hace

| Módulo | Qué resuelve |
|---|---|
| **Panel** | Resumen de equipos: cuántos hay, cuántos están asignados o en mantenimiento y cuántos tickets están abiertos |
| **Equipos** | Inventario con tipo de activo, marca, serie y estado |
| **Equipos de red** | Switches, routers y puntos de acceso |
| **Software** | Licencias y software instalado |
| **Personal y dependencias** | A quién y a qué oficina se asigna cada equipo |
| **Mantenimientos** | Historial de mantenimientos preventivos y correctivos |
| **Tickets** | Pedidos de soporte con su estado: abierto, en proceso o resuelto |
| **Proveedores y marcas** | Catálogos de apoyo |
| **Seguridad y auditoría** | Usuarios, roles y registro de quién cambió qué |

---

## 🏗️ Arquitectura

```
Api           → ASP.NET Core Web API (controladores REST)
Dominio       → entidades, reglas de negocio, EF Core (Code First)
Intercambio   → DTOs
Frontend      → React 19 + Vite + Redux Toolkit
```

- **Arquitectura en capas** con inyección de dependencias.
- **Result Pattern**: los errores se devuelven como respuestas claras, sin excepciones.
- **Borrado lógico** con *query filters* de EF Core: nada se pierde de verdad.
- **Despliegue con Docker.**

---

## 🛠️ Tecnologías

`C#` `.NET 10` `ASP.NET Core` `Entity Framework Core` `PostgreSQL` `React 19` `Vite` `Redux Toolkit` `Docker`

---

## 📸 Capturas

![Panel de Gestión TI](capturas/09-gestion-ti.png)

---

## 👤 Autor

**Cristian Valdez** — [GitHub](https://github.com/CristianValdez1)
