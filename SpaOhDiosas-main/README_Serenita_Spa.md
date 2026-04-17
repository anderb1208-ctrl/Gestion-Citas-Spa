# Serenità Spa — Backend API

Backend completo para la gestión de un spa, con sistema de reservas en línea, chatbot conversacional integrado y panel de administración de citas.

---

## ¿Qué hace este proyecto?

Permite a los clientes del spa consultar servicios, agendar citas y gestionar sus reservas a través de un chat interactivo. Los administradores pueden ver, confirmar y actualizar el estado de las citas desde un panel centralizado.

---

## Funcionalidades principales

- **Chatbot conversacional** — Atiende a los clientes, responde preguntas frecuentes (horarios, ubicación, precios), muestra servicios disponibles y guía al usuario para consultar o modificar sus citas.
- **Sistema de reservas** — Los clientes pueden agendar citas eligiendo servicio, fecha y hora. El sistema verifica disponibilidad en tiempo real y evita solapamientos.
- **Consulta y gestión de citas** — Los clientes pueden ver sus citas próximas, cancelarlas o cambiar la fecha directamente desde el chat, con validación de 24 horas de anticipación.
- **Gestión de sesiones de chat** — Cada conversación tiene una sesión única con historial almacenado en base de datos.
- **Panel admin** — Endpoints para ver todas las citas, filtrar por fecha y actualizar estados (confirmada, cancelada, asistió, no asistió).
- **Formulario de contacto** — Guarda mensajes de clientes en base de datos para seguimiento posterior.

---

## Stack tecnológico

- **Node.js + Express** — Servidor y API REST
- **Supabase** — Base de datos PostgreSQL y cliente en tiempo real
- **Gradio / N8N** — Integración opcional con flujos de automatización para notificaciones
- **uuid** — Generación de sesiones únicas de chat

---

## Endpoints de la API

### Chat
| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/chat/session` | Crea una nueva sesión de chat |
| POST | `/api/chat/message` | Procesa un mensaje y retorna respuesta del bot |
| GET | `/api/chat/services` | Lista los servicios activos |
| POST | `/api/chat/appointments` | Consulta citas de un cliente por documento |

### Reservas
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/slots` | Obtiene horarios disponibles para un servicio y fecha |
| POST | `/api/bookings` | Crea una nueva reserva |
| GET | `/api/bookings/all` | Lista todas las citas (admin) |
| PATCH | `/api/bookings/:id/status` | Actualiza el estado de una cita |

### Otros
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/services` | Lista servicios activos |
| GET | `/api/services/:id` | Detalle de un servicio |
| POST | `/api/contact` | Guarda mensaje de contacto |
| GET | `/api/testimonials` | Lista testimonios |
| GET | `/api/health` | Health check del servidor |

---

## Estructura del proyecto

```
backend/
├── server.js                  # Entrada principal, configuración Express
├── lib/
│   └── supabase.js            # Cliente de Supabase
├── routes/
│   ├── chat.js                # Endpoints del chatbot
│   ├── bookings.js            # Reservas y disponibilidad
│   ├── services.js            # Servicios y testimonios
│   └── contact.js             # Formulario de contacto
└── services/
    └── chatbot.js             # Lógica conversacional del bot
```

---

## Cómo ejecutar el proyecto

1. Clona el repositorio:
```bash
git clone https://github.com/tu-usuario/serenita-spa-backend.git
cd serenita-spa-backend
```

2. Instala las dependencias:
```bash
npm install
```

3. Crea el archivo `.env` con las variables de entorno:
```env
SUPABASE_URL=tu_supabase_url
SUPABASE_ANON_KEY=tu_supabase_anon_key
FRONTEND_URL=http://localhost:5500
PORT=3000
```

4. Inicia el servidor:
```bash
node backend/server.js
```

El servidor queda disponible en `http://localhost:3000`.

---

## Cómo ejecutar los tests

```bash
# Tests unitarios
npm test -- backend/routes/chat.test.js

# Tests de integración (requieren credenciales de Supabase)
npm test -- backend/routes/chat.integration.test.js
```

---

## Variables de entorno requeridas

| Variable | Descripción |
|----------|-------------|
| `SUPABASE_URL` | URL del proyecto en Supabase |
| `SUPABASE_ANON_KEY` | Clave anónima de Supabase |
| `PORT` | Puerto del servidor (por defecto 3000) |
| `FRONTEND_URL` | URL del frontend para configuración de CORS |
| `N8N_CHAT_WEBHOOK` | (Opcional) Webhook de N8N para notificaciones automáticas |

---

## Autor

[Tu nombre]  
[Tu LinkedIn o correo]
