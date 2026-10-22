# Tecnologías y ejecución local

Versiones declaradas en `package.json` de la rama que contiene la implementación documentada:

| Paquete | Versión declarada | Uso |
|---|---|---|
| React / React DOM | `^19.2.8` | Interfaz |
| TypeScript | `~6.0.2` | Tipado |
| Vite | `^8.3.0` | Servidor y build |
| Tailwind CSS | `^4.3.3` | Estilos |
| React Router DOM | `^7.18.3` | Navegación |
| Lucide React | `^1.46.0` | Iconos |
| Vitest | `^5.0.5` | Pruebas |
| Testing Library | `^16.3.3` / `^14.6.8` | Pruebas de UI |
| jsPDF | `^4.2.1` | PDF académico |
| React Signature Canvas | `^1.1.0-alpha.2` | Firma de demostración |

La versión de Node.js debe ser compatible con la versión de Vite instalada; esta Wiki no fija una versión distinta.

## Instalación

Requisitos: Node.js, npm y, para integración, backend Spring Boot local.

```bash
npm install
npm run dev
```

Vite indica la URL local (normalmente `http://localhost:5173`) y proxifica `/api` hacia `http://localhost:8080`.

En PowerShell, si el backend usa otro puerto:

```powershell
$env:ODONTO_API_TARGET = 'http://localhost:18080'
npm run dev -- --port 15173
```

## Comandos

| Comando | Acción |
|---|---|
| `npm run dev` | Inicia Vite |
| `npm run lint` | Ejecuta Oxlint |
| `npm test` | Ejecuta Vitest |
| `npm run build` | TypeScript y build en `dist/` |
| `npm run preview` | Sirve el build localmente |

Para probar una función conectada, iniciar el backend, confirmar el contrato en Swagger y revisar carga, vacío, error, validación y éxito. Un frontend publicado no puede usar el `localhost` de otra computadora.