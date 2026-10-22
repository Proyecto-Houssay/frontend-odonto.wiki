# Arquitectura del frontend

## Estructura

`src/main.tsx` monta la aplicación y `src/App.tsx` define las rutas. `DashboardLayout` compone `Navbar`, `Sidebar` y la vista activa.

```text
src/
├── components/layout/  # DashboardLayout, Navbar, Sidebar
├── pages/              # Dashboard y módulos
├── App.tsx             # Rutas
├── main.tsx            # Entrada React
└── index.css           # Tailwind y estilos globales
```

## Rutas

| Ruta | Módulo |
|---|---|
| `/` | Dashboard |
| `/pacientes` | Pacientes |
| `/odontologos` | Odontólogos |
| `/turnos` | Turnos |
| `/historias-clinicas` | Historias clínicas |
| `/usuarios` | Usuarios |
| `/informes` | Informes y caja (placeholder) |
| `/odontograma` | Odontograma académico |
| `/pacientes/:pacienteId/odontograma` | Odontograma de un paciente |

Las rutas y el layout son compartidos; cada módulo se completa con sus HU/TR.

## API, sesión y estados

En desarrollo Vite proxifica `/api` al backend Spring Boot local, normalmente `http://localhost:8080`. Confirmar endpoints y roles con Swagger. Para un despliegue remoto se necesita una API HTTPS y proxy/CORS configurados; Vercel no alcanza el `localhost` del desarrollador.

El login visual no crea sesión de API. Usar JWT vigente y mostrar 401/403 con claridad. La API es la autoridad final de permisos. Cada vista conectada contempla carga, vacío, error, validación y éxito; los mocks no deben ocultar errores ni aparentar persistencia.

## Odontograma

Es una demostración: tratamientos y precios son ilustrativos; no diagnostica ni cobra. Solo una confirmación de la API acredita persistencia. Ver [Sprint 5](Sprint-5).