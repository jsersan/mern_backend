# UpTask MERN Backend

Backend de una aplicación MERN para gestionar proyectos, usuarios, colaboradores y tareas.

El servidor está construido con Node.js y Express, utiliza MongoDB como base de datos y Socket.IO para actualizar los datos en tiempo real. ([github.com](https://github.com/jsersan/mern_backend/))

## Tecnologías

- Node.js
- Express
- MongoDB
- Mongoose
- JSON Web Tokens
- bcrypt
- Nodemailer
- Socket.IO
- CORS
- dotenv

## Requisitos

- Node.js instalado
- MongoDB local o MongoDB Atlas
- Cuenta SMTP para el envío de correos
- npm

## Instalación

```bash
git clone https://github.com/jsersan/mern_backend.git
cd mern_backend
npm install
```

## Variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
FRONTEND_URL=http://localhost:5173
MONGO_URI=mongodb://localhost:27017/uptask
JWT_SECRET=cambia_esta_clave_por_una_segura
PORT=4000
EMAIL_USER=tu_usuario_smtp
EMAIL_PASS=tu_password_smtp
EMAIL_HOST=smtp.example.com
EMAIL_PORT=2525
```

No subas nunca el archivo `.env` a GitHub. Añádelo al archivo `.gitignore`.

## Ejecución

Modo desarrollo:

```bash
npm run dev
```

Modo producción:

```bash
npm start
```

El servidor se inicia normalmente en:

```text
http://localhost:4000
```

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor con Nodemon |
| `npm start` | Inicia el servidor en modo normal |

## Estructura del proyecto

```text
config/
  db.js                  Conexión con MongoDB

controllers/
  Lógica de usuarios, proyectos y tareas

helpers/
  Funciones auxiliares, JWT, correos e identificadores

middleware/
  Middleware de autenticación

models/
  Modelos de Usuario, Proyecto y Tarea

routes/
  Rutas de la API

index.js                 Configuración del servidor y Socket.IO
package.json             Dependencias y scripts
```

## API

Las rutas protegidas requieren el siguiente encabezado:

```http
Authorization: Bearer <TOKEN_JWT>
```

### Usuarios

| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/api/usuarios` | Registrar un usuario |
| `POST` | `/api/usuarios/login` | Iniciar sesión |
| `GET` | `/api/usuarios/confirmar/:token` | Confirmar una cuenta |
| `POST` | `/api/usuarios/olvide-password` | Solicitar recuperación de contraseña |
| `GET` | `/api/usuarios/olvide-password/:token` | Validar token de recuperación |
| `POST` | `/api/usuarios/olvide-password/:token` | Cambiar contraseña |
| `GET` | `/api/usuarios/perfil` | Obtener el perfil autenticado |

### Proyectos

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/proyectos` | Obtener los proyectos del usuario |
| `POST` | `/api/proyectos` | Crear un proyecto |
| `GET` | `/api/proyectos/:id` | Obtener un proyecto |
| `PUT` | `/api/proyectos/:id` | Actualizar un proyecto |
| `DELETE` | `/api/proyectos/:id` | Eliminar un proyecto |
| `POST` | `/api/proyectos/colaboradores` | Buscar colaboradores |
| `POST` | `/api/proyectos/colaboradores/:id` | Añadir un colaborador |
| `POST` | `/api/proyectos/eliminar-colaborador/:id` | Eliminar un colaborador |

### Tareas

| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/api/tareas` | Crear una tarea |
| `GET` | `/api/tareas/:id` | Obtener una tarea |
| `PUT` | `/api/tareas/:id` | Actualizar una tarea |
| `DELETE` | `/api/tareas/:id` | Eliminar una tarea |
| `POST` | `/api/tareas/estado/:id` | Cambiar el estado de una tarea |

## Socket.IO

El backend utiliza Socket.IO para comunicar cambios en tiempo real entre los usuarios conectados a un proyecto.

### Eventos enviados por el cliente

- `abrir proyecto`
- `nueva tarea`
- `eliminar tarea`
- `actualizar tarea`
- `cambiar estado`

### Eventos recibidos por el cliente

- `tarea agregada`
- `tarea eliminada`
- `tarea actualizada`
- `nuevo estado`

## Modelos principales

### Usuario

- Nombre
- Correo electrónico
- Contraseña cifrada
- Estado de confirmación
- Token de confirmación
- Token de recuperación de contraseña

### Proyecto

- Nombre
- Descripción
- Cliente
- Fecha de entrega
- Creador
- Colaboradores
- Tareas asociadas

### Tarea

- Nombre
- Descripción
- Prioridad
- Estado
- Fecha de entrega
- Proyecto asociado

## Seguridad

- No publiques credenciales en el repositorio.
- Utiliza variables de entorno.
- Usa una clave JWT segura y diferente en cada entorno.
- Configura correctamente los orígenes permitidos por CORS.
- Cambia inmediatamente cualquier credencial que haya sido expuesta.

## Licencia

Este proyecto utiliza la licencia ISC.

## Autor

Txema Serrano

Repositorio:

https://github.com/jsersan/mern_backend
