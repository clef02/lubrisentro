# Stack Técnico Recomendado
Fecha: 2026-02-05
Versión: 0.1

## 1) Objetivo del Stack
Elegir un stack rápido de construir, escalable y con bajo costo operativo en etapa inicial.

## 2) Opción Recomendada (Balance costo/tiempo)
### Frontend
- Web institucional: Next.js (React) + Tailwind.
- App híbrida: React + Vite + PWA (misma base web).

### Backend
- Node.js + NestJS (o Express si se busca simplicidad).
- API REST (v1).

### Base de Datos
- PostgreSQL (Supabase o RDS).

### Autenticación
- JWT + refresh tokens.
- Social login opcional para usuario final.

### Hosting
- Web: Vercel.
- API: Render / Railway / AWS.
- DB: Supabase o AWS RDS.

### CRM
- HubSpot Starter o Zoho CRM.

## 3) Opción Alternativa (Móvil primero)
### App híbrida
- Flutter (Android/iOS).
### Web institucional
- Next.js (React).
### Backend
- Node.js + NestJS.
### DB
- PostgreSQL.

## 4) Opción Enterprise (escalable)
- Backend: Node.js + NestJS + Kubernetes (cuando escale).
- DB: PostgreSQL + Redis para cache.
- Observabilidad: Grafana + Prometheus.

## 5) Recomendación Final
Empezar con **PWA + Next.js + NestJS + PostgreSQL** por velocidad y menor costo.
Luego escalar a Flutter si se necesita experiencia móvil más avanzada.
