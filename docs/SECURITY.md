# 🛡 Security Architecture

La seguridad está distribuida entre diferentes capas:

Frontend:
- Protección de rutas.
- Validaciones.

Application:
- Middleware.
- Server Actions.

Database:
- PostgreSQL.
- Row Level Security.
- Políticas de acceso.


## 🔐 Authentication Flow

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

# 📚 Related Documentation

- [Architecture](ARCHITECTURE.md)
- [Database](DATABASE.md)
- [Infrastructure](INFRASTRUCTURE.md)