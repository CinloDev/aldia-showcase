# 📝 Changelog

Historial de cambios y evolución de AlDía.

Este documento registra las principales funcionalidades, mejoras y cambios relevantes del producto.

---

# v0.2.0 - Calendar & Dashboard Upgrades

## ✨ Added

### 📅 Calendar
- Localización al español para nombres de meses y días.
- Indicador visual azul para identificar días con gastos regulares.
- Panel de configuración (acordeón) para listar, editar y eliminar Gastos Fijos (Vencimientos).
- Gastos fijos con frecuencias configurables (Mensual, Bimestral, Trimestral, Semestral, Anual).
- Fecha de inicio configurable para proyecciones exactas de los vencimientos.

### 📊 Dashboard
- Alerta dinámica de "Próximo Vencimiento" si existe un pago programado en los próximos 7 días, reemplazando a "Último Pago".

---

# v0.1.0 - Production Release

## 🚀 Initial Launch

Primera versión estable de AlDía desplegada en producción.

---

## ✨ Added

### Authentication

- Registro de usuarios.
- Inicio y cierre de sesión.
- Confirmación de correo electrónico.
- Recuperación de contraseña.
- Actualización de contraseña.
- Gestión de sesiones.

---

### 📊 Dashboard

- Dashboard financiero principal.
- Resumen mensual.
- Presupuesto mensual.
- Proyección de gastos.
- Gastos por categoría.
- Historial reciente.
- Métricas financieras.

---

### 💸 Expenses

- Creación de gastos.
- Edición de gastos.
- Eliminación de gastos.
- Historial financiero.
- Filtros por fecha.
- Filtros por categoría.
- Gastos personales.
- Gastos compartidos.
- Gestión de comprobantes.

---

### 👥 Groups

- Creación de grupos.
- Edición de grupos.
- Gestión de miembros.
- Invitaciones mediante enlace.
- Roles dentro del grupo.
- Balances independientes.

---

### 🎯 Savings Goals

- Creación de metas de ahorro.
- Seguimiento de progreso.
- Registro de aportes.
- Historial de objetivos completados.

---

### 💳 Cards

- Registro de tarjetas.
- Administración de información bancaria.
- Visualización de límites.

---

### 📅 Calendar

- Calendario financiero.
- Visualización de movimientos por fecha.
- Navegación temporal.

---

### 👤 Profile

- Perfil de usuario.
- Actualización de avatar.
- Configuración personal.
- Presupuesto mensual.

---

### 🎨 Experience

- Diseño responsive.
- Tema claro.
- Tema oscuro.
- Tema del sistema.
- Componentes reutilizables.
- Interfaz basada en sistema de diseño.

---

## 🔒 Security

Implementado:

- Supabase Authentication.
- PostgreSQL Row Level Security.
- Protección de rutas privadas.
- Separación de información entre usuarios.
- Validaciones de acceso.

---

## ☁️ Infrastructure

Configurado:

- Deploy mediante Vercel.
- Base de datos PostgreSQL con Supabase.
- Supabase Storage.
- Emails transaccionales mediante Resend.

---

## ⚡ Performance

Optimizaciones:

- Next.js App Router.
- Server Components.
- Server Actions.
- Optimización automática de imágenes.
- Conversión de imágenes a WebP.

---

# 🔮 Future Releases

Las próximas versiones continuarán incorporando:

- Gastos recurrentes.
- Reportes avanzados.
- OCR para comprobantes.
- Integraciones financieras.
- Automatizaciones.
- Inteligencia artificial aplicada al análisis financiero.