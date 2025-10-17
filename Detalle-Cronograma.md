
## 📘 Detalle por Fase

### 🟨 **Semanas 1–2: Planificación y Requisitos**
**Objetivo:** Establecer el alcance para desarrollar la app desde cero.  
**Tareas Principales:**
- Recopilar requisitos: Registro con GPS, verificación por cámara, dashboard para notificaciones (avisos, feriados, novedades).  
- Crear *user stories*: Ej. “Como admin, quiero enviar avisos push a empleados.”  
- Estimar recursos: Tiempo, herramientas, riesgos (permisos, sensores).  
- Configurar herramientas: Git, entornos de desarrollo (VS Code).  
- Documentar: Documento de requisitos, backlog en Trello/Jira, diagrama de flujo.  

---

### 🟦 **Semanas 3–4: Diseño**
**Objetivo:** Crear diseños visuales y técnicos.  
**Tareas Principales:**
- Diseñar UI/UX: Login, dashboard, pantallas de registro.  
- Definir arquitectura: Frontend móvil, backend (Firebase/AWS), WebSockets para comunicación.  
- Prototipar mockups interactivos en Figma.  
- Validar compliance: Permisos de GPS/cámara.  
- Revisión: Presentar Figma a la empresa.  

---

### 🟩 **Semanas 5–6: Desarrollo – Sprint 1 (Autenticación y GPS)**
**Objetivo:** Implementar el núcleo funcional.  
**Tareas Principales:**
- Autenticación: Login para empleados/admins (Firebase Auth).  
- GPS: Captura de ubicación para check-in/out (Google Maps API).  
- Pantalla principal: Estructura base del dashboard.  
- Pruebas unitarias: Para login y GPS.  
- Commits: Control de versiones en Git.  

---

### 🟩 **Semanas 7–8: Desarrollo – Sprint 2 (Cámara y Controles)**
**Objetivo:** Añadir sensores y sección de noticias.  
**Tareas Principales:**
- Cámara: Captura de fotos para verificación (Camera plugin).  
- Sección de noticias: Feed dinámico desde Firestore.  
- Almacenamiento: Guardar fotos en Firebase Storage.  
- Controles: Validar ubicación vs. oficina.  
- Revisión: Demo interna del módulo.  

---

### 🟦 **Semanas 9–10: Desarrollo – Sprint 3 (Notificaciones y Dashboard)**
**Objetivo:** Completar notificaciones y chats.  
**Tareas Principales:**
- Notificaciones push: Avisos y feriados (Firebase Cloud Messaging).  
- Chats en tiempo real (Firestore Realtime).  
- Integrar dashboard con noticias y chats.  
- Pruebas de integración.  
- Refactorizar código y preparar beta.  

---

### ⚫ **Semanas 11–12: Desarrollo – Sprint 4 (Escalabilidad y Refinamientos)**
**Objetivo:** Asegurar escalabilidad y completar features.  
**Tareas Principales:**
- Escalabilidad: Soporte para múltiples usuarios.  
- Edge cases: Sin conexión, permisos denegados, fallos en sensores.  
- Refinar UI/UX: Basado en feedback interno.  
- Pruebas end-to-end: Flujo completo.  
- Preparar versión beta externa.  

---

### ⚪ **Semana 13: Pruebas Iniciales y Usabilidad**
**Objetivo:** Validar funcionalidades y usabilidad.  
**Tareas Principales:**
- Pruebas funcionales: Registro GPS/cámara, notificaciones.  
- Pruebas de integración: Backend con frontend.  
- Sesiones de usabilidad con usuarios piloto.  
- Bug fixing basado en feedback.  

---

### 🟩 **Semana 14: Pruebas Avanzadas y Optimización**
**Objetivo:** Finalizar pruebas y optimizar para lanzamiento.  
**Tareas Principales:**
- Pruebas de rendimiento (100+ usuarios).  
- Seguridad: Encriptación, pruebas de penetración.  
- Cross-platform: Test en Android (9–15) e iOS (15–18).  
- Optimización: Consumo de GPS, compresión de imágenes.  
- Feedback final y ajustes.  

---

### 🟨 **Semana 15: Despliegue y Cierre**
**Objetivo:** Lanzar la app y cerrar el proyecto.  
**Tareas Principales:**
- Publicar en stores: Subir APK/IPA a Google Play / App Store.  
- Desplegar backend y asegurar estabilidad.  
- Monitoreo inicial: Analytics de uso y fallos.  
- Documentar: Guías de usuario y administrador.  
- Cierre: Lecciones aprendidas y plan de actualizaciones.  
