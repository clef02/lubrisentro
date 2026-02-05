diff --git a/c:\Users\COREi5\Desktop\react\bases\pruevacodex\README.md b/c:\Users\COREi5\Desktop\react\bases\pruevacodex\README.md
new file mode 100644
--- /dev/null
+++ b/c:\Users\COREi5\Desktop\react\bases\pruevacodex\README.md
@@ -0,0 +1,66 @@
+# Lubrisentro (MotorPoint)
+
+Plataforma SaaS para lubricentros/talleres y usuarios finales. Reemplaza Excel/WhatsApp con un sistema centralizado de servicios, vehiculos, clientes, historial y suscripciones.
+
+## Requisitos
+- Node.js 18+
+- Cuenta de Supabase
+
+## Configuracion rapida
+1. Crear archivo `.env` en `apps/web`:
+```
+NEXT_PUBLIC_SUPABASE_URL=...
+NEXT_PUBLIC_SUPABASE_ANON_KEY=...
+```
+
+2. Instalar y levantar:
+```
+cd apps/web
+npm install
+npm run dev
+```
+
+## Rutas principales
+- Landing: `/`
+- Login: `/auth/login`
+- Registro: `/auth/registro`
+
+### Admin
+- `/admin`
+- `/admin/negocios`
+- `/admin/usuarios`
+- `/admin/servicios`
+- `/admin/suscripciones`
+- `/admin/reportes`
+- `/admin/configuracion`
+
+### Negocio
+- `/negocio`
+- `/negocio/empleados`
+- `/negocio/clientes`
+- `/negocio/vehiculos`
+- `/negocio/servicios`
+- `/negocio/historial`
+- `/negocio/suscripcion`
+- `/negocio/configuracion`
+
+### Cliente (B2C)
+- `/cliente`
+- `/cliente/historial`
+- `/cliente/suscripcion`
+- `/cliente/perfil`
+
+## Supabase (SQL)
+Scripts listos en:
+- `apps/web/supabase/schema.sql`
+- `apps/web/supabase/auth_triggers.sql`
+- `apps/web/supabase/seed.sql`
+
+Sugerido:
+1. Ejecutar `schema.sql`
+2. Ejecutar `auth_triggers.sql`
+3. Ejecutar `seed.sql` (opcional)
+
+## Notas
+- `.env` no se sube al repo (esta ignorado).
+- Para rol admin, asigna `role: "admin"` en metadata del usuario en Supabase.
