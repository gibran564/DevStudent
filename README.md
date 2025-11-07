# 🧠 DevStudent – Plataforma Educativa para Programación

![Banner](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow) ![Next.js](https://img.shields.io/badge/Frontend-Next.js-blue) ![Firebase](https://img.shields.io/badge/Backend-Firebase-orange) ![License](https://img.shields.io/badge/Licencia-Creative%20Commons-green)

## 📘 Descripción General

**DevStudent** es una plataforma educativa (*LMS*) desarrollada por **Eclipsis Dev Labs**, división técnica de **Eclipsis Group**, fundada por [Christian Espituñal](https://github.com/ChristianEspitunal).
Su objetivo es mejorar el aprendizaje de programación integrando un entorno práctico con editor de código, gestión de cursos, tareas y calificaciones.

> Proyecto académico desarrollado en el **Instituto Tecnológico de Durango (TecNM)** con fines educativos y de portafolio profesional.

---

## 🚀 Características Principales

* 🧑‍🏫 Gestión de usuarios: docentes y estudiantes con roles definidos.
* 📚 Creación y administración de cursos y tareas.
* 💻 Editor de código **Monaco** embebido con vista previa sandbox.
* 🧩 Integración con **Firebase Auth**, **Firestore** y **Hosting**.
* 📊 Dashboard académico para seguimiento y calificaciones.
* 🪶 Diseño responsivo con **TailwindCSS**.

---

## 🧩 Arquitectura del Proyecto

**Frontend:** Next.js + TypeScript + TailwindCSS
**Backend:** Firebase Functions (Node.js)
**Base de datos:** Firestore
**Autenticación:** Firebase Auth (JWT)
**Infraestructura:** Firebase Hosting

```
📂 devstudent/
 ┣ 📁 src/
 ┃ ┣ 📂 components/
 ┃ ┣ 📂 pages/
 ┃ ┣ 📂 hooks/
 ┃ ┣ 📂 context/
 ┃ ┗ 📜 App.tsx
 ┣ 📁 public/
 ┣ 📜 tailwind.config.js
 ┣ 📜 package.json
 ┣ 📜 README.md
 ┗ 📜 firebase.json
```

---

## ⚙️ Instalación y Configuración

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/ChristianEspitunal/devstudent.git
cd devstudent
```

### 2️⃣ Instalar dependencias

```bash
npm install
```

### 3️⃣ Configurar variables de entorno

Crea un archivo `.env.local` con tus credenciales de Firebase:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=xxxx
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=xxxx
NEXT_PUBLIC_FIREBASE_PROJECT_ID=xxxx
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=xxxx
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=xxxx
NEXT_PUBLIC_FIREBASE_APP_ID=xxxx
```

### 4️⃣ Ejecutar el entorno de desarrollo

```bash
npm run dev
```

---

## 🧠 Roadmap del Proyecto

| Sprint   | Fecha             | Objetivo                             |
| -------- | ----------------- | ------------------------------------ |
| Sprint 1 | 1–7 nov 2025      | Fundamentos y autenticación          |
| Sprint 2 | 8–14 nov 2025     | Gestión de cursos y tareas (docente) |
| Sprint 3 | 15–21 nov 2025    | Flujo de estudiantes y editor Monaco |
| Sprint 4 | 22–28 nov 2025    | Calificaciones y refinamiento visual |
| Sprint 5 | 29 nov–5 dic 2025 | Testing, corrección y demo           |
| Sprint 6 | 6–11 dic 2025     | Entrega final y exposición           |

---

## 🧱 Estado del Desarrollo

| Módulo                   | Estado            |
| ------------------------ | ----------------- |
| Autenticación y roles    | ✅ Completado      |
| Gestión de cursos        | ⚙️ En progreso    |
| Editor de código Monaco  | 🔄 En integración |
| Calificación y dashboard | 🔜 Pendiente      |
| Deploy en Firebase       | 🔜 Próximamente   |

---

## 🧩 Tecnologías Utilizadas

* **Next.js** (Frontend)
* **TypeScript**
* **TailwindCSS**
* **Firebase (Auth, Firestore, Hosting)**
* **Node.js (Cloud Functions)**

---

## 🧪 Testing y Calidad

* Pruebas manuales por sprint.
* Validación funcional de editor, autenticación y flujo de entrega.
* Configuración para pruebas locales con Firebase Emulator.

---

## 📄 Licencia

Proyecto con fines académicos bajo licencia **Creative Commons Attribution-NonCommercial 4.0 (CC BY-NC 4.0)**.
Puedes usarlo, modificarlo o compartirlo, **siempre que cites la autoría original** y no lo utilices con fines comerciales.

---

## 👨‍💻 Autor

**Christian Espituñal**
Estudiante de Ingeniería en Sistemas Computacionales – *TecNM Durango*
Fundador de **Eclipsis Group** / División **Eclipsis Dev Labs**

🌐 [LinkedIn](https://www.linkedin.com/in/christianespitunal) · [Portafolio](https://eclipsis.dev) · [Instagram](https://www.instagram.com/christianespitunal)
