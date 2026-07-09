# ☁️ Infrastructure

## Overview

AlDía utiliza una infraestructura cloud moderna basada en servicios administrados.

La plataforma fue diseñada para operar en producción utilizando una arquitectura serverless, reduciendo la complejidad operativa y permitiendo escalar funcionalidades de manera progresiva.

La infraestructura principal está compuesta por:

- Vercel para hosting y despliegue.
- Supabase para backend, base de datos y almacenamiento.
- Resend para servicios de correo transaccional.

---

# 🏗 Infrastructure Architecture

```text
                         Usuario

                            |
                            v

                       Internet

                            |
                            v

                         Vercel

              ┌─────────────┴─────────────┐

              v                           v

        Next.js Application          Edge Network


                            |
                            v

                       Supabase

        ┌───────────────────┼───────────────────┐

        v                   v                   v

 PostgreSQL            Authentication        Storage


                            |

                            v

                         Resend

                    Email Services