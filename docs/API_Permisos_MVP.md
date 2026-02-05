# API y Permisos — MVP
Fecha: 2026-02-05
Versión: 0.1

## 1) Convenciones
- Todas las rutas usan prefijo `/api/v1`.
- Autenticación con token (JWT o similar).
- Cada request incluye `tenant_id` (negocio) cuando aplica.
- Respuestas con estructura: `data`, `error`, `meta`.

## 2) Roles
- admin_global
- negocio_admin
- empleado
- usuario_final

## 3) Endpoints por Módulo
### Auth
- POST `/auth/register` (usuario_final, negocio_admin)
- POST `/auth/login`
- POST `/auth/logout`
- POST `/auth/invite-employee` (negocio_admin)

Permisos:
- `register`: abierto
- `invite-employee`: solo negocio_admin

### Negocios
- GET `/negocios` (admin_global)
- GET `/negocios/:id` (admin_global, negocio_admin)
- POST `/negocios` (admin_global)
- PATCH `/negocios/:id` (admin_global)
- PATCH `/negocios/:id/status` (admin_global)

### Empleados
- GET `/negocios/:id/empleados` (admin_global, negocio_admin)
- POST `/negocios/:id/empleados` (negocio_admin)
- PATCH `/empleados/:id` (negocio_admin)
- PATCH `/empleados/:id/status` (negocio_admin)

### Usuarios Finales
- GET `/usuarios` (admin_global)
- GET `/usuarios/:id` (admin_global, usuario_final)
- PATCH `/usuarios/:id` (usuario_final)

### Vehículos
- GET `/usuarios/:id/vehiculos` (usuario_final, admin_global)
- POST `/usuarios/:id/vehiculos` (usuario_final) *validar límite*
- PATCH `/vehiculos/:id` (usuario_final)
- DELETE `/vehiculos/:id` (usuario_final)

### Servicios
- GET `/negocios/:id/servicios` (admin_global, negocio_admin, empleado)
- POST `/negocios/:id/servicios` (negocio_admin, empleado)
- PATCH `/servicios/:id` (negocio_admin, empleado)
- PATCH `/servicios/:id/estado` (negocio_admin, empleado)

### Historial
- GET `/vehiculos/:id/historial` (usuario_final, negocio_admin, empleado)
- GET `/usuarios/:id/historial` (negocio_admin)

### Suscripciones
- GET `/suscripciones/:propietario_tipo/:propietario_id` (admin_global, propietario)
- POST `/suscripciones` (admin_global)
- PATCH `/suscripciones/:id` (admin_global)

### Planes
- GET `/planes` (admin_global, negocio_admin, usuario_final)
- POST `/planes` (admin_global)
- PATCH `/planes/:id` (admin_global)

### Referidos
- GET `/referidos/:usuario_id` (usuario_final, admin_global)
- POST `/referidos` (usuario_final)
- PATCH `/referidos/:id/activar` (admin_global)

## 4) Reglas de Permisos Clave
- Todo `empleado` está aislado a su `negocio_id`.
- `usuario_final` solo puede acceder a sus propios vehículos e historial.
- `negocio_admin` puede acceder solo a datos de su negocio.
- `admin_global` tiene acceso completo.

## 5) Validaciones Críticas
- Limitar 2 vehículos si no hay suscripción activa.
- Servicios deben tener `vehiculo_id` y `negocio_id` válidos.
- Cambios de estado de servicio deben seguir flujo permitido.

## 6) Estados de Servicio
- pendiente
- en_proceso
- finalizado
- cancelado

## 7) Eventos y Auditoría
- Guardar `created_by`, `updated_by`.
- Guardar historial de cambios de estado de servicio.
