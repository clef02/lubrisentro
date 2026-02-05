# UX MVP — Pantallas y Flujos
Fecha: 2026-02-05
Versión: 0.1

## 1) Principios UX
- Operación rápida con mínimo clics.
- Evitar sobrecarga cognitiva: mostrar solo lo necesario por rol.
- Confirmaciones claras en acciones críticas.
- Estados visibles en servicios.

## 2) Mapa de Pantallas (por Rol)
### Administrador General
- Login
- Dashboard global
- Validación de cuentas (negocios/usuarios)
- Gestión de suscripciones y planes
- Gestión de negocios
- Gestión de usuarios
- Reportes básicos

### Lubricentro / Taller (Admin Negocio)
- Login
- Dashboard negocio
- Empleados (lista, alta, roles)
- Clientes/Usuarios (lista, alta)
- Vehículos (lista, alta)
- Servicios (crear, estados)
- Historial (por cliente y vehículo)
- Suscripción (plan, pagos)
- Configuración del negocio

### Empleado
- Login
- Dashboard operativo
- Servicios (crear, estado)
- Historial (consulta)
- Clientes (alta y edición básica)

### Usuario Final
- Login/Registro
- Mis vehículos (máx 2 free)
- Historial por vehículo
- Suscripción (upgrade si excede)
- Perfil

## 3) Flujos Clave (Wireflow Textual)
### 3.1 Registro Lubricentro
Registro -> Estado pendiente -> Validación Admin -> Activación -> Configuración inicial negocio

### 3.2 Registro Usuario Final
Registro -> Añadir vehículo 1 -> Añadir vehículo 2 -> Intento vehículo 3 -> Mostrar paywall -> Upgrade plan

### 3.3 Alta de Empleado (Admin Negocio)
Empleados -> Crear -> Asignar rol -> Enviar invitación -> Empleado activa cuenta

### 3.4 Registro de Servicio (Empleado)
Servicios -> Crear -> Seleccionar cliente/vehículo -> Estado inicial -> Guardar -> Historial actualizado

### 3.5 Cambio de Estado de Servicio
Pendiente -> En proceso -> Finalizado -> Cierre con comprobante/QR (opcional)

### 3.6 Consulta Historial
Historial -> Filtros (cliente/vehículo/fecha) -> Ver detalle -> Notas internas

## 4) Componentes UI Reutilizables
- AppBar con selector de rol (solo admin global).
- Tarjetas KPI (servicios, clientes, pendientes).
- Tabla con filtros rápidos.
- Modal de confirmación para acciones críticas.
- Badges de estado (pendiente, en proceso, finalizado).
- Paywall simple para límite de vehículos.

## 5) Estados y Mensajes
- Estado vacío: “Aún no hay servicios registrados”.
- Error validación: “Completa los campos requeridos”.
- Paywall: “Tu plan permite 2 vehículos. Actualiza para agregar más”.
- Éxito: “Servicio registrado correctamente”.

## 6) Recomendaciones UX
- Dashboard como vista principal para todos los roles.
- Formularios cortos con autocompletado cuando sea posible.
- Evitar listas largas sin búsqueda o filtros.
- Accesibilidad: contraste alto en estados y botones.
