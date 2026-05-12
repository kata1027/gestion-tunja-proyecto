# Gestión Tunja

Sistema web de administración para pequeños negocios de Tunja, Boyacá. Permite a tenderos, papelerías, ferreterías y panaderías gestionar inventario, clientes y ventas, reemplazando el cuaderno de papel por una herramienta moderna y confiable.

## Arquitectura

- **Monorepo pnpm** con artifacts y libs compartidas.
- **Frontend** (`artifacts/gestion-tunja`): React + Vite + Tailwind v4 + shadcn/ui + Recharts + Wouter.
- **Backend** (`artifacts/api-server`): Express 5 + Drizzle ORM + PostgreSQL.
- **Auth**: Clerk (provisionado por Replit) — cookies de sesión en web; multi-tenancy por `userId` de Clerk.
- **Contrato API**: OpenAPI en `lib/api-spec/openapi.yaml`. Codegen con Orval produce hooks de React Query (`@workspace/api-client-react`) y schemas Zod (`@workspace/api-zod`).
- **DB**: schemas en `lib/db/src/schema/` (`products`, `customers`, `sales`, `sale_items`); todas con `userId` para aislar datos por usuario.

## Funcionalidades

- Panel principal con KPIs (ventas hoy/mes, ticket promedio, productos, stock bajo, clientes), gráfico de ventas de 14 días, productos más vendidos y ventas recientes.
- CRUD de productos con búsqueda, alertas de stock bajo, vista dedicada de productos por agotarse.
- CRUD de clientes con historial de compras y total gastado por cliente.
- Registro de ventas tipo POS: selección de productos, cantidades, cliente opcional, método de pago (efectivo, tarjeta, transferencia, Nequi, Daviplata, otro), notas y descuento de inventario automático en transacción.
- Páginas públicas de marca (landing, sign-in, sign-up) personalizadas en español con identidad visual de Boyacá.

## Comandos

- `pnpm --filter @workspace/api-spec run codegen` — regenera hooks y schemas tras cambios en OpenAPI.
- `pnpm --filter @workspace/db run push` — aplica cambios de schema a la base de datos.
- `pnpm run typecheck` — typecheck completo del monorepo.
