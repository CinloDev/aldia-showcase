# 🗄 Database Architecture

## Overview

AlDía utiliza PostgreSQL como motor principal de base de datos mediante Supabase.

El modelo de datos fue diseñado para soportar la gestión de finanzas personales y colaborativas, permitiendo que cada usuario pueda administrar información propia y participar en grupos compartidos manteniendo aislamiento y seguridad de los datos.

La arquitectura de base de datos está enfocada en:

- Integridad de información financiera.
- Separación entre usuarios y grupos.
- Escalabilidad del modelo.
- Seguridad mediante Row Level Security (RLS).

---

# 🏗 Database Architecture

                         ┌───────────────┐
                         │   Auth Users  │
                         │ (Supabase)    │
                         └───────┬───────┘
                                 │
                                 │ 1:1
                                 │
                         ┌───────▼───────┐
                         │    Profiles   │
                         │               │
                         │ - name        │
                         │ - avatar      │
                         │ - preferences │
                         └───────┬───────┘
                                 │
                 ┌───────────────┼────────────────┐
                 │               │                │
                 │               │                │
          ┌──────▼──────┐ ┌─────▼──────┐ ┌──────▼──────┐
          │   Goals     │ │   Cards    │ │   Groups    │
          │             │ │            │ │             │
          │ Savings     │ │ Credit     │ │ Shared      │
          │ Objectives  │ │ Cards      │ │ Spaces      │
          └─────────────┘ └────────────┘ └──────┬──────┘
                                                │
                                                │ 1:N
                                                │
                                      ┌─────────▼─────────┐
                                      │  Group Members    │
                                      │                   │
                                      │ - user_id         │
                                      │ - group_id        │
                                      │ - role            │
                                      └─────────┬─────────┘
                                                │
                                                │
                                                ▼
                                      ┌─────────────────┐
                                      │    Expenses     │
                                      │                 │
                                      │ - amount        │
                                      │ - category      │
                                      │ - date          │
                                      │ - user_id       │
                                      │ - group_id      │
                                      └────────┬────────┘
                                               │
                                               │ 1:1
                                               │
                                               ▼
                                      ┌─────────────────┐
                                      │    Receipts     │
                                      │                 │
                                      │ Supabase        │
                                      │ Storage Files   │
                                      └─────────────────┘


RELACIONES PRINCIPALES

Auth User
    │
    └── Profile (1:1)

User
    │
    ├── Goals (1:N)
    │
    ├── Cards (1:N)
    │
    ├── Groups (N:M)
    │          │
    │          └── Group Members
    │
    ├── Recurring Expenses (1:N)
    │
    └── Expenses (1:N)
               │
               └── Receipts


SECURITY LAYER

All Tables
    │
    ▼
Row Level Security (RLS)
    │
    ├── User ownership validation
    ├── Group membership validation
    └── Data isolation

---

# 📚 Related Documentation

- [Architecture](ARCHITECTURE.md)
- [Security](SECURITY.md)
- [Features](FEATURES.md)