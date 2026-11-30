# No Hay Plata

Aplicación web personal para organizar las finanzas: cuentas físicas, destinos del dinero (personal, negocio y ahorros), movimientos, deudas y un módulo de negocio con ventas, compras y stock. Los datos de cada usuario están aislados mediante autenticación y RLS de Supabase.

> **Estado:** en desarrollo. Finanzas y Deudas tienen funcionalidad; Inicio, Negocio (Stock, Ventas, Compras) y el resto de secciones de la barra lateral están en progreso o son provisionales ("Próximamente"). Las migraciones de Supabase requieren aprobación explícita antes de aplicarse en remoto (ver [supabase/README.md](supabase/README.md)).

## Tecnologías

- **Frontend:** React 19, TypeScript, Vite 8
- **Backend:** Supabase (Auth, PostgreSQL, RLS, funciones RPC)
- **Cliente:** `@supabase/supabase-js`
- **Calidad:** ESLint 10 con `typescript-eslint` y plugins de React
- **CLI de Supabase:** fijada como dependencia de desarrollo (`supabase` 3.0.0)

## Estructura de carpetas

```text
no-hay-plata/
├── index.html
├── vite.config.ts
├── src/
│   ├── App.tsx              # Enrutado por hash, sesión y estructura principal
│   ├── main.tsx
│   ├── componentes/         # Componentes comunes y menú lateral
│   ├── modulos/             # Pantallas: Acceso, Inicio, Finanzas, Deudas, Stock, etc.
│   ├── servicios/           # Cliente Supabase, RPC, navegación y lógica de datos
│   └── estilos/             # CSS por área (app, acceso, finanzas, modulos)
└── supabase/
    ├── config.toml          # Configuración local de Supabase
    ├── migrations/          # Migraciones SQL (incrementales)
    ├── tests/               # Pruebas SQL (finanzas, deudas/negocio)
    ├── scripts/             # Script de respaldo cifrado de Auth
    ├── FINANZAS.md          # Diseño del módulo de Finanzas
    ├── RECUPERACION_AUTH.md # Procedimiento de recuperación de Auth
    └── README.md            # Flujo de migraciones y respaldos
```

## Requisitos

- Node.js y npm (el proyecto no declara una versión concreta en `package.json`; por completar)
- Un proyecto de Supabase con las variables de entorno indicadas abajo
- Opcional, para trabajar con migraciones: Supabase CLI (se ejecuta con `npx --no-install supabase`) y Docker si se usa la pila local

## Instalación

```bash
git clone https://github.com/Pardave03/no-hay-plata.git
cd no-hay-plata
npm install
cp .env.example .env.local
# Edita .env.local con los valores de tu proyecto
```

## Variables de entorno

Definidas en `.env.example` (el archivo `.env.local` no debe subirse al repositorio):

| Variable | Uso |
|---|---|
| `VITE_SUPABASE_URL` | URL del proyecto de Supabase |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Clave publicable (anon) de Supabase |

La aplicación lanza un error al iniciar si alguna de estas dos variables falta.

## Cómo ejecutarlo

```bash
npm run dev       # Servidor de desarrollo con Vite
npm run build     # Verificación de tipos (tsc -b) y build de producción
npm run preview   # Sirve el build generado
npm run lint      # ESLint
```

## Funcionalidades principales

- **Autenticación:** registro, inicio de sesión y cierre de sesión con Supabase Auth; perfil creado automáticamente al registrarse.
- **Finanzas:**
  - Cuentas físicas (dónde está el dinero) y destinos (personal, negocio, ahorros), con la invariante de que la suma de saldos físicos es igual a la suma de destinos.
  - Saldo inicial por cuenta, ingresos y gastos, transferencias entre cuentas y redistribución entre destinos.
  - Categorías, fecha de operación y anulación de movimientos.
  - Las operaciones se hacen mediante funciones RPC (`finanzas_crear_cuenta`, `finanzas_registrar_saldo_inicial`, `finanzas_registrar_movimiento`, `finanzas_transferir`, `finanzas_redistribuir`, `finanzas_anular_movimiento`). Cada operación monetaria lleva un `operacion_id` para evitar duplicados al reintentar.
- **Deudas:** registro de deudas y sus pagos (tablas `deudas` y `deuda_pagos`).
- **Negocio:** subsecciones Ventas, Compras y Stock; la pantalla de Stock ya existe. Las tablas base (`productos`, `ventas`, `venta_items`, `compras`, `compra_items`, `inventario_ajustes`, `pedidos`) están definidas en migraciones.
- **Otras secciones previstas:** Mis hojas, Pedidos, Ahorros, Reportes y Configuración (actualmente provisionales).

Más detalle del diseño de Finanzas en [supabase/FINANZAS.md](supabase/FINANZAS.md).

## Base de datos

Migraciones en `supabase/migrations/`. Crean, entre otras, las tablas `deudas`, `deuda_pagos`, `hojas`, `metas_ahorro`, `productos`, `ventas`, `venta_items`, `compras`, `compra_items`, `inventario_ajustes` y `pedidos`, además de las funciones RPC de Finanzas. Las tablas `perfiles`, `cuentas`, `categorias`, `movimientos`, `asignaciones_dinero` e `historial_asignaciones` ya existían en el proyecto remoto antes de las migraciones versionadas (según [supabase/README.md](supabase/README.md)). El estado del proyecto remoto y el procedimiento de respaldo antes de migrar están en ese mismo documento.

## Autor

**Pardave03**
