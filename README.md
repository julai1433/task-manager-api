# task-manager-api

# Task Manager API - Requisitos

Sistema backend para gestionar tareas y proyectos.

## Funcionalidades Principales

- **Autenticación**: Registro y login de usuarios con JWT
- **Tareas**: CRUD completo de tareas
- **Proyectos**: Organizar tareas en proyectos
- **Asignación**: Asignar tareas a usuarios
- **Estados**: Pendiente, En Progreso, Completada
- **Prioridades**: Baja, Media, Alta, Urgente

## Stack Técnico Preferido

- **Backend**: TypeScript con Express.js
- **Base de datos**: PostgreSQL
- **ORM**: Prisma (preferencia) o TypeORM
- **Testing**: Jest con Supertest
- **Validación**: Zod o class-validator
- **Documentación**: Swagger/OpenAPI

## Requisitos Técnicos

- **Seguridad**:
  - Passwords encriptados con bcrypt
  - JWT con refresh tokens
  - Rate limiting
  - Input sanitization

- **Performance**:
  - Paginación en listados
  - Índices en BD
  - Cache con Redis (opcional)

- **Testing**:
  - Mínimo 80% cobertura
  - Tests unitarios e integración
  - TDD approach

## Arquitectura

- Clean Architecture / Layered
- Separación: Controllers → Services → Repositories
- Manejo de errores centralizado
- Logging estructurado

## CI/CD

- GitHub Actions
- Tests automáticos en PR
- Linting y format check

---
*This project is being initialized with Claude Code.*
