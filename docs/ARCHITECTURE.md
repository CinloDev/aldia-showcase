# 🏗 Architecture

## Overview

AlDía utiliza una arquitectura full-stack moderna basada en **Next.js App Router**, organizada mediante una estructura modular orientada a dominios funcionales.

El objetivo principal de la arquitectura es mantener una separación clara entre:

- Presentación.
- Lógica de negocio.
- Acceso a datos.
- Servicios externos.
- Componentes reutilizables.

Esta organización permite evolucionar la plataforma incorporando nuevos módulos sin afectar funcionalidades existentes.

---

# 🧩 High Level Architecture

AlDía está construido utilizando una arquitectura serverless moderna.

```text
                        Usuario
                           |
                           v

                    Next.js Application
                           |
        ┌──────────────────┼──────────────────┐
        |                  |                  |
        v                  v                  v

   App Router        Server Actions      Client Components

        |                  |                  |
        └──────────────────┼──────────────────┘

                           |
                           v

                    Supabase Platform

        ┌──────────────────┼──────────────────┐
        |                  |                  |
        v                  v                  v

 Authentication      PostgreSQL          Storage

                           |
                           v

                    Row Level Security

---


# 🧱 Architectural Layers

AlDía está organizado en distintas capas con responsabilidades separadas.

```text
┌───────────────────────────────┐
│        Presentation Layer      │
│  Next.js Pages / Components    │
└───────────────┬───────────────┘
                |
                v
┌───────────────────────────────┐
│        Feature Layer           │
│  Domain Logic / Components     │
│  Server Actions                │
└───────────────┬───────────────┘
                |
                v
┌───────────────────────────────┐
│        Data Layer              │
│  Supabase Client              │
│  PostgreSQL                   │
└───────────────┬───────────────┘
                |
                v
┌───────────────────────────────┐
│        Infrastructure Layer    │
│  Vercel / Supabase / Resend    │
└───────────────────────────────┘

---

## 2. 📂 Project Structure

Después metería el árbol resumido:

```md
# 📂 Project Structure

```text
src/
├── app/
├── components/
├── features/
├── lib/
└── utils/


---

## 3. 🔄 Data Flow

Esta es importante para un técnico:

```md
# 🔄 Data Flow

El flujo general de una operación financiera es:

```text
Usuario
  |
  v
Component UI
  |
  v
Server Action
  |
  v
Supabase Client
  |
  v
PostgreSQL
  |
  v
RLS Policy
  |
  v
Response


---

## 4. 🔐 Authentication Flow

Muy importante porque es una app financiera:

```md
# 🔐 Authentication Flow

```text
Registro
   |
   v
Supabase Auth
   |
   v
Email Confirmation
   |
   v
Session Created
   |
   v
Middleware Validation
   |
   v
Protected Routes


---

## 5. 🧩 Domain Modules

Esto vende mucho el producto:

```md
# 🧩 Domain Modules

AlDía está dividido en módulos funcionales independientes:

| Módulo | Responsabilidad |
|-|-|
| Dashboard | Métricas y visualización financiera |
| Expenses | Gestión de movimientos |
| Groups | Finanzas colaborativas |
| Goals | Objetivos de ahorro |
| Calendar | Vista temporal de movimientos |
| Profile | Gestión del usuario |
| Settings | Preferencias del sistema |


# ⚡ Server Actions Architecture

Cada feature contiene sus propias acciones del servidor.

Ejemplo:

features/
└── expenses/
    ├── actions.ts
    ├── components/
    └── utils/


Las Server Actions son responsables de:

- Comunicación con Supabase.
- Mutaciones de datos.
- Validaciones.
- Operaciones sensibles.

---

# 📚 Related Documentation

- [Tech Stack](TECH_STACK.md)
- [Database](DATABASE.md)
- [Security](SECURITY.md)
- [Infrastructure](INFRASTRUCTURE.md)
