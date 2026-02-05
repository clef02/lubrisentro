# Lubrisentro (MotorPoint)

Plataforma SaaS para lubricentros/talleres y usuarios finales. Reemplaza Excel/WhatsApp con un sistema centralizado de servicios, vehiculos, clientes, historial y suscripciones.

## Requisitos
- Node.js 18+
- Cuenta de Supabase

## Configuracion rapida
1. Crea el archivo `.env` en `apps/web`:

```bash
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

2. Instala y levanta:

```bash
cd apps/web
npm install
npm run dev
```

## Rutas principales
- Landing: `/`
- Login: `/auth/login`
- Registro: `/auth/registro`

### Admin
- `/admin`
- `/admin/negocios`
- `/admin/usuarios`
- `/admin/servicios`
- `/admin/suscripciones`
- `/admin/reportes`
- `/admin/configuracion`

### Negocio
- `/negocio`
- `/negocio/empleados`
- `/negocio/clientes`
- `/negocio/vehiculos`
- `/negocio/servicios`
- `/negocio/historial`
- `/negocio/suscripcion`
- `/negocio/configuracion`

### Cliente (B2C)
- `/cliente`
- `/cliente/historial`
- `/cliente/suscripcion`
- `/cliente/perfil`

## Supabase (SQL)
Scripts listos en:
- `apps/web/supabase/schema.sql`
- `apps/web/supabase/auth_triggers.sql`
- `apps/web/supabase/seed.sql`

Orden sugerido:
1. Ejecutar `schema.sql`
2. Ejecutar `auth_triggers.sql`
3. Ejecutar `seed.sql` (opcional)

## Notas
- `.env` no se sube al repo (esta ignorado).
- Para rol admin, asigna `role: "admin"` en metadata del usuario en Supabase.
