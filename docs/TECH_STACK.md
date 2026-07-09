# ⚙️ Tech Stack

## Overview

AlDía está construido utilizando un stack moderno orientado al desarrollo de aplicaciones web escalables.

La arquitectura combina un frontend full-stack basado en Next.js, servicios cloud administrados mediante Supabase y herramientas especializadas para mejorar la experiencia de usuario, seguridad y rendimiento.

---

# 🖥 Frontend

## Next.js

**Framework principal de aplicación**

AlDía utiliza Next.js con App Router como base de la aplicación.

Responsabilidades:

- Routing.
- Renderizado de páginas.
- Server Components.
- Server Actions.
- Middleware.
- Optimización de recursos.

Versión utilizada:


---

## React

React es utilizado para construir la interfaz mediante componentes reutilizables.

Permite:

- Composición de interfaces.
- Manejo de estados.
- Componentización de funcionalidades.
- Creación de experiencias dinámicas.

Versión utilizada:


---

## TypeScript

Todo el proyecto está desarrollado utilizando TypeScript.

Beneficios:

- Tipado estático.
- Mayor seguridad durante el desarrollo.
- Mejor mantenibilidad.
- Mejor experiencia de desarrollo.

---

# 🎨 UI & Design System

## Tailwind CSS

Utilizado como sistema principal de estilos.

Permite:

- Desarrollo rápido de interfaces.
- Diseño consistente.
- Responsive design.
- Integración con tokens visuales.

Versión utilizada:


---

## shadcn/ui

AlDía utiliza componentes basados en shadcn/ui.

Responsable de:

- Componentes accesibles.
- Sistema visual consistente.
- Componentes reutilizables.

---

## Radix UI

Utilizado como base para componentes interactivos accesibles.

Incluye componentes como:

- Modales.
- Dropdowns.
- Diálogos.
- Elementos de interacción.

---

## Lucide Icons

Biblioteca utilizada para iconografía del sistema.

Permite mantener una interfaz visual consistente.

---

# ✨ Experiencia de Usuario

## Framer Motion

Utilizado para animaciones e interacciones visuales.

Aplicaciones:

- Transiciones.
- Feedback visual.
- Microinteracciones.

---

## next-themes

Gestiona el sistema de temas de la aplicación.

Soporta:

- Tema claro.
- Tema oscuro.
- Tema del sistema.

---

# 📊 Visualización de Datos

## Recharts

Biblioteca utilizada para generar gráficos financieros.

Aplicaciones:

- Estadísticas.
- Métricas del dashboard.
- Visualización de gastos.
- Evolución financiera.

---

## React Day Picker

Utilizado para el calendario financiero.

Permite:

- Navegación temporal.
- Selección de fechas.
- Visualización de movimientos.

---

# 🧠 Backend & Data Platform

## Supabase

Supabase funciona como plataforma backend principal.

Servicios utilizados:

### Authentication

Responsable de:

- Registro de usuarios.
- Login.
- Confirmación de correo.
- Recuperación de contraseña.
- Gestión de sesiones.

---

### PostgreSQL

Base de datos principal de la aplicación.

Almacena:

- Usuarios.
- Grupos.
- Gastos.
- Metas.
- Tarjetas.
- Configuraciones.

---

### Row Level Security (RLS)

Sistema de seguridad aplicado directamente en PostgreSQL.

Permite:

- Aislamiento de información.
- Control de acceso por usuario.
- Protección de datos compartidos.

---

### Supabase Storage

Utilizado para almacenamiento de archivos.

Actualmente gestiona:

- Avatares.
- Comprobantes de gastos.

---

# 📩 Servicios Externos

## Resend

Servicio utilizado para emails transaccionales.

Aplicaciones:

- Confirmación de cuenta.
- Recuperación de contraseña.
- Comunicaciones del sistema.

---

# 🖼 Procesamiento de Imágenes

## Browser Image Compression

Utilizado para optimización de imágenes antes del almacenamiento.

Proceso:

Imagen original
|
v
Compresión
|
v
Conversión optimizada
|
v
Supabase Storage

Beneficios:

- Menor consumo de almacenamiento.
- Mejor rendimiento.
- Cargas más rápidas.

---

# 🧰 Herramientas de Desarrollo

## ESLint

Utilizado para:

- Análisis estático.
- Calidad del código.
- Detección de errores.

---

## TypeScript Compiler

Utilizado para:

- Validación de tipos.
- Seguridad durante compilación.

---

# ☁️ Hosting & Deployment

## Vercel

Plataforma utilizada para desplegar la aplicación.

Responsabilidades:

- Hosting.
- Builds automáticos.
- Deploy continuo.
- Distribución global.

---

# 📦 Package Management

## pnpm

Utilizado como gestor de paquetes.

Beneficios:

- Instalaciones rápidas.
- Manejo eficiente de dependencias.
- Lockfile reproducible.

---

# 🏗 Arquitectura del Stack

Resumen visual:

                Usuario

                   |
                   v

              Vercel CDN

                   |
                   v

             Next.js 16

    ┌──────────────┼──────────────┐

    v              v              v

 React        Server Actions    Middleware

                   |
                   v

              Supabase

    ┌──────────────┼──────────────┐

    v              v              v
    
                   |

                   v

                Resend

                
---

# 📌 Stack Summary

| Categoría | Tecnología |
|---|---|
| Framework | Next.js 16 |
| UI Library | React 19 |
| Lenguaje | TypeScript |
| Estilos | Tailwind CSS 4 |
| Componentes | shadcn/ui + Radix UI |
| Base de datos | PostgreSQL |
| Backend Platform | Supabase |
| Authentication | Supabase Auth |
| Storage | Supabase Storage |
| Emails | Resend |
| Hosting | Vercel |
| Gráficos | Recharts |
| Animaciones | Framer Motion |
| Package Manager | pnpm |

---

# Summary

AlDía utiliza un stack moderno orientado a construir aplicaciones SaaS escalables, combinando desarrollo frontend avanzado con servicios cloud administrados.

La elección tecnológica permite mantener una plataforma rápida, segura y preparada para incorporar nuevas funcionalidades.

