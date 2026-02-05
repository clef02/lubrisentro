# Arquitectura MVP — MotorPoint (DuDu Service)
Fecha: 2026-02-05
Versión: 0.1

## 1) Objetivo Técnico del MVP
Construir el núcleo operativo que reemplaza Excel/cuadernos/WhatsApp en lubricentros y talleres, con control de usuarios, vehículos, servicios e historial, incluyendo límites de suscripción B2C y administración B2B.

## 2) Módulos del MVP (Orden de Implementación)
1. Autenticación y roles.
2. Empresas (lubricentros/talleres) y empleados.
3. Usuarios finales y vehículos.
4. Servicios y estados.
5. Historial y consulta.
6. Suscripciones y límites.
7. Geolocalización (listado + mapa).
8. Integración básica CRM.
9. Referidos.

## 3) Roles y Permisos (Matriz Resumida)
### Administrador General
- CRUD global: negocios, usuarios, empleados, servicios.
- Validar/activar/desactivar cuentas.
- Gestionar suscripciones y planes.
- Dashboard global.

### Lubricentro/Taller (Admin del negocio)
- CRUD de empleados, clientes, vehículos y servicios propios.
- Configuración del negocio.
- Ver historial completo del negocio.
- Administración de suscripción del negocio.

### Empleado
- Crear/editar servicios.
- Consultar historial.
- Crear/editar clientes.
- Sin acceso a suscripción ni configuración avanzada.

### Usuario Final
- CRUD de vehículos propios (2 gratis).
- Ver historial propio.
- Suscripción para vehículos adicionales.

## 4) Entidades Principales (Modelo de Datos Base)
### Usuario
Campos: id, nombre, email, teléfono, rol, estado, created_at

### Negocio (Lubricentro/Taller)
Campos: id, nombre_comercial, ruc_nit, dirección, ciudad, geoloc, estado, created_at

### Empleado
Campos: id, usuario_id, negocio_id, rol_interno, estado

### Vehículo
Campos: id, usuario_id, marca, modelo, placa, año, vin, estado

### Servicio
Campos: id, negocio_id, vehiculo_id, empleado_id, fecha, estado, observaciones, comprobante_url

### Historial
Campos: id, vehiculo_id, servicio_id, notas_internas, creado_por, created_at

### Suscripción
Campos: id, propietario_tipo (usuario/negocio), propietario_id, plan_id, estado, fecha_inicio, fecha_fin

### Plan
Campos: id, tipo (B2B/B2C), nombre, límites, precio, estado

### Referido
Campos: id, usuario_id, codigo, invitado_email, estado, fecha_activacion

## 5) Reglas de Negocio Clave
- Usuario final: 2 vehículos gratis, bloqueo al exceder si no hay suscripción activa.
- Empleado: permisos limitados, sin acceso a configuración del negocio ni suscripción.
- Negocio: acceso total dentro de su propia cuenta.
- Admin general: control global y validaciones.
- Servicios: siempre asociados a vehículo y negocio.

## 6) Flujos Críticos (MVP)
### Registro de Lubricentro
1. Registro inicial.
2. Estado pendiente.
3. Validación manual admin.
4. Activación y configuración inicial.

### Registro Usuario Final
1. Registro.
2. Alta de vehículos (hasta 2).
3. Bloqueo al exceder y sugerencia de plan.

### Servicio
1. Empleado crea servicio.
2. Asocia vehículo.
3. Estado (pendiente, en proceso, finalizado).
4. Comprobante/QR opcional.
5. Historial actualizado.

## 7) Integraciones MVP
- CRM: sincronización de registros básicos (usuarios y negocios).
- WhatsApp: botón directo desde negocio/app.

## 8) Consideraciones Técnicas Iniciales
- Multitenancy: cada negocio aislado por `negocio_id`.
- Auditoría: guardar `created_by` y `updated_by` en entidades clave.
- Seguridad: validaciones por rol en backend y frontend.
- Escalabilidad: separar módulos por dominio.
