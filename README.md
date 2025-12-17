# API REST para Gestión de Usuarios

Una API RESTful con Node.js, Express y MongoDB para manejar usuarios (CRUD) con autenticación JWT.

## Instalación
1. Clona: `git clone https://github.com/tuusuario/api-usuarios.git`
2. Instala: `npm install`
3. Configura `.env` con tu MONGO_URI y JWT_SECRET.
4. Ejecuta: `npm run dev`

## Endpoints
- POST /api/users/register
- POST /api/users/login
- GET /api/users (requiere token)
- GET /api/users/:id
- PUT /api/users/:id
- DELETE /api/users/:id

## Tecnologías
- Node.js, Express, MongoDB, JWT, bcryptjs
