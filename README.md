<div align="center">

<img src="public/favicon.svg" width="84" alt="Logo de Developer OS">

# Developer OS

**Tu centro de mando personal para programar, estudiar y cumplir metas.**
Proyectos, tareas, estudio, objetivos, documentos y GitHub, todo en un solo lugar.

[![Ver en vivo](https://img.shields.io/badge/Ver_en_vivo-developer--os--steel.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://developer-os-steel.vercel.app/)

[![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Estado](https://img.shields.io/badge/Estado-En_desarrollo-F59E0B?style=flat-square)]()

</div>

---

## 💡 ¿Qué es esto, en palabras simples?

Si estudias o programas, seguro te pasa: las tareas están en una app, los apuntes en otra, las metas en una libreta y los proyectos... en la cabeza.

**Developer OS junta todo eso en un solo sitio.** Creas tus proyectos, anotas lo que tienes que hacer, registras cuánto estudias, te pones metas con barra de avance, guardas tus archivos y conectas tu cuenta de GitHub para ver cómo trabajas *de verdad*. Cada persona ve **solo sus propios datos**.

---

## ✨ Qué puedes hacer

| Módulo | Para qué sirve |
|---|---|
| 🗂️ **Projects** | Un lugar para cada proyecto: estado (activo, pausado, completado o archivado), prioridad (baja, media o alta) y enlace a su repositorio. |
| ✅ **Tasks** | Tareas con fecha límite y prioridad, ligadas a un proyecto. Cambia su estado (pendiente, en progreso, completada o cancelada) desde la misma tarjeta. |
| 📚 **Learning** | Temas que estás aprendiendo, su progreso y las sesiones de estudio que les dedicas. |
| 🎯 **Goals** | Objetivos con meta numérica, categoría y fecha límite. Registras avances con notas y ves el porcentaje en una barra. |
| 📄 **Documents** | Sube tus archivos (con barra de progreso), organízalos por categoría, búscalos y ábrelos con enlaces temporales y seguros. |
| 🐙 **GitHub** | Conecta tu cuenta e importa tus repositorios con un clic. |
| 📈 **Metrics** | Un resumen de tu actividad para entender en qué inviertes tu tiempo. |
| 👤 **Profile** | Tu perfil y la configuración de tu cuenta. |

También incluye **modo claro/oscuro**, sonido de clics opcional y un sitio público de presentación (Inicio, Producto, Cómo funciona y Meta).

---

## 🧭 Mapa de la aplicación

| Zona | Rutas |
|---|---|
| **Sitio público** | `/` · `/producto` · `/como-funciona` · `/meta` |
| **Acceso** | `/login` · `/register` · `/forgot-password` · `/auth/reset-password` · `/auth/callback` |
| **App privada** (requiere sesión) | `/dashboard` · `/projects` · `/tasks` · `/learning` · `/goals` · `/documents` · `/github` · `/metrics` · `/profile` |

Las rutas privadas están protegidas: si no has iniciado sesión, te redirigen al acceso.

---

## 🛠️ Tecnologías

| Capa | Herramientas |
|---|---|
| Interfaz | React 19, TypeScript, React Router 7, Lucide Icons |
| Estilos | Tailwind CSS 4 + hojas de estilo propias por sección |
| Build | Vite 8 |
| Backend como servicio | Supabase (autenticación con PKCE, base de datos PostgreSQL y Storage) |
| Calidad | Oxlint |
| Despliegue | Vercel (con *rewrite* para que las rutas de la SPA funcionen al recargar) |

**Datos que maneja** (tablas de Supabase): `projects`, `tasks`, `learning_topics`, `study_sessions`, `goals`, `goal_progress`, `documents`, `github_connections` y `github_repositories`.

---

## 🚀 Ponlo a funcionar en tu computador

**Necesitas:** [Node.js](https://nodejs.org/) y un proyecto gratuito de [Supabase](https://supabase.com/).

```bash
# 1. Clona el repositorio
git clone https://github.com/Sergio-Bustos/developer-os
cd developer-os

# 2. Instala las dependencias
npm install

# 3. Crea un archivo .env.local en la raíz con tus claves de Supabase
#    (Supabase → Project Settings → API)
VITE_SUPABASE_URL=https://TU-PROYECTO.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=tu-clave-publica

# 4. Arranca el modo desarrollo
npm run dev
```

Luego abre la dirección que muestre la terminal (normalmente `http://localhost:5173`).

> 🔐 Usa únicamente la clave **pública (publishable)** de Supabase. Nunca pongas una clave de servicio (*service role*) en un proyecto de frontend. El archivo `.env*` ya está ignorado por Git.

> ℹ️ Este repositorio contiene la aplicación (frontend). Las tablas, el bucket de archivos y las políticas de seguridad viven en tu proyecto de Supabase, así que debes crearlos allí con los nombres de la sección anterior. Para importar repositorios, activa además GitHub como proveedor de inicio de sesión en Supabase.

### Comandos disponibles

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo con recarga instantánea |
| `npm run build` | Revisa los tipos con TypeScript y genera la versión de producción |
| `npm run preview` | Sirve localmente la versión de producción |
| `npm run lint` | Analiza el código con Oxlint |

---

## 📁 Estructura del proyecto

```
developer-os/
├── public/                  # Íconos, favicon y sonido de clic
├── src/
│   ├── pages/               # Una pantalla por archivo (Dashboard, Tasks, Goals...)
│   │   └── siteContent.ts   # Textos de las páginas públicas
│   ├── components/          # Piezas reutilizables (layouts, rutas protegidas, diálogos...)
│   ├── context/
│   │   └── AuthContext.tsx  # Estado de la sesión del usuario
│   ├── lib/
│   │   ├── supabase.ts      # Cliente de Supabase
│   │   └── clickSound.ts    # Sonido de clic
│   ├── App.tsx              # Definición de rutas
│   └── ui-*.css             # Estilos por zona (shell, dashboard, pages, github)
├── vercel.json              # Reescritura de rutas para la SPA
└── vite.config.ts
```

---

## 🔒 Privacidad y seguridad

- Inicio de sesión con flujo **PKCE** y renovación automática de la sesión.
- Cada tabla está pensada para usarse con **Row Level Security** de Supabase: el usuario solo accede a sus propios registros.
- Los archivos se abren mediante **enlaces temporales**, no públicos.

---

## 🗺️ Hacia dónde va

Developer OS está **en desarrollo activo**. En el horizonte: automatizaciones y funciones con inteligencia artificial que conviertan tu actividad en recomendaciones útiles.

---

<div align="center">

Hecho por **[Sergio Bustos](https://github.com/Sergio-Bustos)** · Palmira, Colombia 🇨🇴
*Porque organizar tu trabajo también es parte de programar.*

</div>
