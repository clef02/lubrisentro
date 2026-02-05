# Modelo de Datos — Detallado
Fecha: 2026-02-05
Versión: 0.1

## 1) Convenciones
- IDs como UUID.
- Campos `created_at`, `updated_at`.
- Soft delete opcional con `deleted_at`.
- Multitenancy por `negocio_id`.

## 2) Tablas y Campos
### usuarios
- id
- nombre
- email (único)
- telefono
- password_hash
- rol (admin_global, negocio_admin, empleado, usuario_final)
- estado (pendiente, activo, suspendido)
- created_at
- updated_at

### negocios
- id
- nombre_comercial
- ruc_nit
- direccion
- ciudad
- pais
- geoloc_lat
- geoloc_lng
- estado (pendiente, activo, suspendido)
- created_at
- updated_at

### empleados
- id
- usuario_id (FK usuarios)
- negocio_id (FK negocios)
- rol_interno (admin, operativo, lectura)
- estado
- created_at
- updated_at

### clientes
- id
- negocio_id (FK negocios)
- usuario_id (FK usuarios) *opcional*
- nombre
- telefono
- email
- created_at
- updated_at

### vehiculos
- id
- usuario_id (FK usuarios)
- cliente_id (FK clientes) *opcional*
- marca
- modelo
- placa
- año
- vin
- estado
- created_at
- updated_at

### servicios
- id
- negocio_id (FK negocios)
- vehiculo_id (FK vehiculos)
- cliente_id (FK clientes)
- empleado_id (FK empleados)
- fecha_servicio
- estado (pendiente, en_proceso, finalizado, cancelado)
- observaciones
- comprobante_url
- created_at
- updated_at

### historial_servicios
- id
- servicio_id (FK servicios)
- vehiculo_id (FK vehiculos)
- notas_internas
- creado_por (FK usuarios)
- created_at

### suscripciones
- id
- propietario_tipo (usuario, negocio)
- propietario_id
- plan_id (FK planes)
- estado (activa, vencida, cancelada)
- fecha_inicio
- fecha_fin
- created_at
- updated_at

### planes
- id
- tipo (B2B, B2C)
- nombre
- precio
- moneda
- limites (json)
- estado
- created_at
- updated_at

### referidos
- id
- usuario_id (FK usuarios)
- codigo
- invitado_email
- estado (pendiente, activado)
- fecha_activacion
- created_at

## 3) Reglas de Integridad
- Un usuario final solo puede crear vehículos asociados a su `usuario_id`.
- Un empleado siempre pertenece a un negocio.
- Un servicio siempre requiere `vehiculo_id` y `negocio_id`.
- Un negocio solo ve datos con su `negocio_id`.

## 4) Índices sugeridos
- usuarios.email (único)
- vehiculos.placa
- servicios.negocio_id + fecha_servicio
- empleados.negocio_id
- clientes.negocio_id
