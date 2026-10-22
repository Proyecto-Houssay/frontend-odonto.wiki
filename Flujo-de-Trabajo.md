# Flujo de trabajo

## Ramas y revisión

- `develop` es la base de integración acordada.
- Trabajar en ramas individuales y abrir Pull Requests hacia `develop`.
- No integrar directamente en `main`; publicar después de revisar y validar la integración.
- Vincular cada PR con las HU/TR y el milestone correspondientes.
- El backlog, la Wiki y el README pueden organizarse sin integrar el código a `main` o `develop`.

## Issues

Cada HU/TR tiene código propio y número GitHub independiente. Usar milestones por sprint. Responsables y fechas se acuerdan durante la planificación. Mantener una issue abierta mientras falte un criterio; no renumerar requisitos según el contador de GitHub.

## Revisión funcional

Confirmar endpoints y roles con Swagger; validar request/response; probar 401/403, errores de red, validaciones y estados de carga/vacío/error/éxito. Identificar los mocks. Ejecutar y registrar pruebas relevantes antes de cerrar una issue.

## Datos y Definition of Done

No versionar `.env`, credenciales, JWT ni datos reales. Cerrar una issue cuando sus criterios estén verificados, las pruebas relevantes pasen y el cambio se haya revisado por PR. Un placeholder no completa una HU funcional.