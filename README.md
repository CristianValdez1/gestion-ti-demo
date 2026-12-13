# ParqueTI · Gestión de equipos TI y tickets de soporte

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

Sistema web para que el área de informática de una institución **controle su parque informático**: qué equipos hay, quién tiene cada uno, qué se les hizo y cuándo. Cada equipo tiene su **ficha con todo su historial**: entregas, devoluciones, mantenimientos, cambios de piezas y tickets.

> *IT asset management for an institution: hardware inventory with full traceability, assignments, preventive and corrective maintenance, part replacements and support tickets.*

**[▶ Probar la demo](https://gestiontidemo.netlify.app/)**: elige arriba si entras como Jefe de TI, Técnico o Usuario.

[![Probar la demo](https://img.shields.io/badge/▶_Probar_la_demo-4F6150?style=for-the-badge)](https://gestiontidemo.netlify.app/) [![Ver la arquitectura](https://img.shields.io/badge/Ver_la_arquitectura-E0B26E?style=for-the-badge)](https://github.com/CristianValdez1/agrocaja-arquitectura)

> **Sobre el código de este repositorio:** la demo está hecha en HTML, CSS y JavaScript para que funcione en cualquier navegador sin instalar nada, con datos inventados. **El sistema real está hecho en C# (.NET), React y PostgreSQL**, con arquitectura en capas. Ese código es privado porque se hizo para una institución; aquí se muestra cómo funciona y cómo está armado.
>
> **¿Quieres ver cómo está hecho por dentro?** La arquitectura en capas que uso en .NET y React está en [agrocaja-arquitectura](https://github.com/CristianValdez1/agrocaja-arquitectura), con pruebas automáticas, JWT y Docker.

![Ficha de un equipo con su historial](capturas/09-gestion-ti.png)

---

## Qué puedes probar

| Rol | Qué hace |
|---|---|
| **Jefe de TI** | Ve el tablero con lo que necesita atención, entrega y recibe equipos, programa mantenimientos, asigna tickets a los técnicos y revisa la auditoría. |
| **Técnico** | Ve su trabajo del día, atiende tickets y mantenimientos, y registra cambios de piezas con foto y motivo. |
| **Usuario** | Ve los equipos a su cargo, reporta un problema y califica la atención. |

Un ticket recorre todo el camino: **el usuario lo crea → el jefe lo asigna → el técnico lo atiende y lo cierra → el usuario lo califica**. Cada paso queda en el historial del equipo y en la auditoría.

---

## Qué hace el sistema real

| Módulo | Qué resuelve |
|---|---|
| **Equipos** | Código patrimonial, serie, tipo, marca, proveedor, factura, garantía, fotos y estado |
| **Componentes** | Procesador, memoria, disco y demás piezas de cada equipo |
| **Software y licencias** | Programas instalados, código de licencia y fecha de vencimiento |
| **Red** | IP, MAC, puerta de enlace y VLAN |
| **Asignaciones** | A qué persona y a qué oficina se entrega cada equipo, y cuándo lo devuelve |
| **Mantenimientos** | Preventivos y correctivos, con técnicos, trabajo realizado y cambio de piezas |
| **Tickets** | Prioridad, categoría, técnico, tiempo de atención, calificación y piezas cambiadas |
| **Avisos** | Licencias y garantías por vencer, mantenimientos próximos o atrasados |
| **Seguridad y auditoría** | Usuarios, roles con permisos por menú y registro de quién cambió qué |

---

## Arquitectura

```
Api           → ASP.NET Core Web API (controladores REST)
Dominio       → entidades, reglas de negocio, Entity Framework Core
Intercambio   → DTOs
Frontend      → React + Vite
```

- **Arquitectura en capas** con inyección de dependencias.
- **Borrado lógico**: nada se pierde, el historial de cada equipo se conserva.
- **Auditoría** de cada cambio: quién, qué, cuándo y desde dónde.

---

## Capturas

| Tablero del jefe de TI | Inventario de equipos |
|---|---|
| ![Tablero](capturas/01-tablero.png) | ![Equipos](capturas/02-equipos.png) |
| **Tickets de soporte** | **Mantenimientos** |
| ![Tickets](capturas/03-tickets.png) | ![Mantenimientos](capturas/05-mantenimientos.png) |

---

**Cristian Valdez** · [Portafolio](https://cristianvaldez.netlify.app/) · [GitHub](https://github.com/CristianValdez1)
