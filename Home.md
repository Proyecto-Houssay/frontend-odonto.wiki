# Novadent — Wiki del frontend

Documentación del frontend del sistema de gestión odontológica Novadent: arquitectura, tecnologías, flujo de trabajo y backlog.

## Propósito

Organizar la experiencia digital para pacientes, profesionales, turnos e información clínica respetando los permisos y contratos de la API.

## Principios

- En modo conectado, el backend es la fuente de verdad.
- Los datos mock se identifican como demostración y no se presentan como persistidos.
- La autorización de la API no se reemplaza ocultando opciones en la interfaz.
- No subir JWT, contraseñas, `.env` ni datos personales reales.
- El odontograma actual es académico y requiere validación profesional antes de cualquier uso asistencial.

## Tecnologías

React 19, TypeScript, Vite, Tailwind CSS v4, React Router DOM v7 y Lucide React. Para pruebas se usan Vitest y Testing Library. Ver [Tecnologías y ejecución](Tecnologias-y-Ejecucion).

## Planificación

El backlog está organizado en milestones de Sprint 0 a Sprint 6. Sprint 0 y Sprint 1 siguen incompletos; Sprint 2–6 están planificados. Las issues permanecen abiertas hasta verificar sus criterios.

Los números `#13` o `#44` son identificadores de GitHub; `HU-02` y `TR-28` son códigos de requisito. Ver [Product Backlog](Product-Backlog).

## Mapa de la Wiki

- [Arquitectura](Arquitectura-Frontend)
- [Tecnologías y ejecución](Tecnologias-y-Ejecucion)
- [Product Backlog](Product-Backlog)
- [Flujo de trabajo](Flujo-de-Trabajo)
- [Sprint 0](Sprint-0) · [Sprint 1](Sprint-1) · [Sprint 2](Sprint-2) · [Sprint 3](Sprint-3) · [Sprint 4](Sprint-4) · [Sprint 5](Sprint-5) · [Sprint 6](Sprint-6)

## Repositorios

- [Frontend Novadent](https://github.com/Proyecto-Houssay/frontend-odonto)
- [Backend odontológico](https://github.com/Proyecto-Houssay/backend-odonto)