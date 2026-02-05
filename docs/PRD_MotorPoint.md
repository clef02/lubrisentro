# PRD — MotorPoint (DuDu Service)
Fecha: 2026-02-05
Versión: 0.1

## 1) Resumen
MotorPoint (DuDu Service) es una plataforma SaaS B2B/B2C para el sector automotriz que centraliza la operación de lubricentros y talleres, y brinda a usuarios finales un historial vehicular confiable. Su objetivo es reemplazar procesos manuales (Excel, cuadernos, WhatsApp) por un sistema digital claro, escalable y monetizable.

## 2) Objetivos del Producto
- Sustituir la operación manual con flujos digitales claros.
- Establecer un sistema de roles y permisos jerárquicos.
- Crear un historial vehicular confiable y consultable.
- Habilitar monetización por suscripciones B2B y B2C.
- Reducir tiempos administrativos y errores operativos.

## 3) Alcance por Fases
### Fase 1 — Branding + Infraestructura
- Identidad visual.
- Dominio, hosting y SSL.
- Correos corporativos.
- CRM con registros y dashboards básicos.

### Fase 2 — Web + App Híbrida
- Sitio web institucional.
- App híbrida (PWA/Flutter) con roles, permisos, servicios e historial.
- Integración CRM.
- Referidos (incluido).
- Puntos (opcional).

## 4) Usuarios y Roles
### Administrador General (DuDu Service)
- Valida lubricentros y usuarios.
- Activa/desactiva cuentas.
- Gestiona suscripciones.
- Supervisa el sistema completo.

### Lubricentro / Taller (Administrador del negocio)
- Control total de su cuenta y operación.
- Crea empleados, asigna roles.
- Gestiona clientes, servicios e historial.
- Administra su suscripción.

### Empleado Lubricentro
- Registra servicios.
- Consulta historial.
- Gestión básica de clientes.
- Sin acceso a configuración administrativa.

### Usuario Final (Dueño de vehículo)
- Gestiona vehículos (2 gratis).
- Historial de servicios por vehículo.
- Suscripción para más de 2 vehículos.

## 5) Funcionalidades Clave (MVP)
- Registro y validación de lubricentros.
- Gestión de empleados y permisos.
- Registro de vehículos y servicios.
- Historial por vehículo y por cliente.
- Citas / estado de servicio.
- Geolocalización de talleres adheridos.
- Control de límite de vehículos y suscripción.
- CRM sincronizado.
- Referidos con código único.

## 6) Reglas de Negocio
- Usuario final: 2 vehículos gratis, bloqueo al exceder si no hay suscripción activa.
- Empleados: roles restringidos, sin acceso a suscripción o configuración global.
- Lubricentro: acceso total de su negocio.
- Administrador general: control global y validación.

## 7) Métricas de Éxito (KPI)
- Tasa de conversión registro -> activación.
- Lubricentros activos por mes.
- Servicios registrados por negocio.
- Usuarios finales activos por mes.
- Tasa de suscripción B2C y B2B.

## 8) Riesgos y Mitigaciones
- Baja adopción: onboarding guiado y plantillas.
- Datos incompletos: validaciones obligatorias.
- Procesos informales: capacitación y soporte.

## 9) Fuera de Alcance (por ahora)
- ERP completo.
- Integraciones contables complejas.
- Gestión de inventarios avanzada.

## 10) Roadmap 90 Días (Inicial)
### Semana 1-2
- Branding y manual básico.
- Definición de stack técnico.
- Arquitectura de datos base.

### Semana 3-4
- CRM configurado.
- Web institucional (estructura + copy).
- Prototipo UX (low fidelity).

### Semana 5-6
- Desarrollo de autenticación.
- Módulos: usuarios, roles, vehículos.

### Semana 7-8
- Módulos: servicios, historial, estados.
- Suscripciones y límites.

### Semana 9-10
- Geolocalización y mapa.
- Integración CRM.

### Semana 11-12
- Pruebas internas.
- Ajustes UX y performance.
- Preparación para lanzamiento piloto.
