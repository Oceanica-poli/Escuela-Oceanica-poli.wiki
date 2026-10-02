# 📌 Requerimientos y Alcance del Sistema

Este documento detalla los Requisitos Funcionales (RF), Requisitos No Funcionales (RNF) y el alcance general del **Sistema de Gestión y Seguimiento del Proceso Formativo en la Academia de Natación Oceánica**.

---

## 🎯 Requisitos Funcionales (RF)

| ID | Nombre del Requisito | Descripción | Rol de Usuario |
| :---: | :--- | :--- | :---: |
| **RF1** | **Registro y actualización de información** | Permite registrar y actualizar la información de los estudiantes, seguimiento de habilidades adquiridas y áreas de mejora. | Administrador |
| **RF2** | **Acceso al historial del estudiante** | Permite a los profesores acceder al historial consolidado de un estudiante para evaluar su estado real de aprendizaje. | Profesor |
| **RF3** | **Asignación de estudiantes a profesores** | Permite asignar estudiantes a profesores según su nivel de habilidad, cupos y experiencia. | Administrador |
| **RF4** | **Generación de informes personalizados** | Permite generar reportes e informes sobre el progreso, habilidades y recomendaciones para acudientes/estudiantes. | Profesor |
| **RF5** | **Programación de citas y horarios** | Permite crear y programar sesiones y clases para los profesores y estudiantes. | Administrador |

---

## 🔒 Requisitos No Funcionales (RNF)

| ID | Requisito | Descripción |
| :---: | :--- | :--- |
| **NF1** | **Seguridad** | Garantizar la protección de datos sensibles. Las contraseñas se almacenan mediante algoritmos de hash seguro. |
| **NF2** | **Escalabilidad** | Arquitectura modular en capas preparada para adaptarse al crecimiento en estudiantes y clases. |
| **NF3** | **Usabilidad** | Interfaz web intuitiva y *responsive* diseñada para facilitar la navegación a profesores y administradores. |
| **NF4** | **Disponibilidad** | Sistema web accesible 24/7 en entorno de producción. |
| **NF5** | **Rendimiento** | Capacidad de respuesta óptima ante consultas complejas e indicadores estadísticos. |

---

## 🧩 Alcance por Módulos

1. **Gestión de Usuarios:** Autenticación por roles (Administrador, Profesor, Estudiante), recuperación de contraseña y edición de perfil.
2. **Gestión de Estudiantes:** Registro, actualización, consulta y activación/inactivación.
3. **Gestión de Clases:** Creación de clases, programación de sesiones, asignación y validación de cupos/solapamientos.
4. **Control de Asistencia:** Registro por sesión, porcentaje acumulado, alertas por inasistencias y reportes.
5. **Seguimiento del Progreso:** Parametrización de niveles y criterios técnicos, evaluaciones periódicas y línea de tiempo.
6. **Historial Académico:** Consulta consolidada de asistencias y evaluaciones con exportación en PDF.
7. **Reportes y Consultas:** Indicadores estadísticos, panel de control y filtros combinados.

---

## 📅 Planificación por Semestres

| Semestre | Avance | Entregables |
| :---: | :---: | :--- |
| **Quinto** | 30% | Documentación técnica completa y prototipo funcional en hosting de los Módulos 1 y 2. |
| **Sexto** | 60% | Desarrollo completo de Módulos 3 (Clases), 4 (Asistencia), 5 (Progreso) y 6 (Historial). |
| **Séptimo** | 10% | Módulo 7 (Reportes), pruebas del sistema integral y despliegue final en producción. |

---

## ⛔ Fuera del Alcance

* 📱 Aplicación móvil nativa.
* 💳 Pasarela de pagos o facturación de mensualidades.
* 📩 Envío de notificaciones masivas por SMS o correo.
* 🏢 Gestión de múltiples sedes o franquicias.
* 👥 Módulo de nómina o recursos humanos.
* 🤖 Analítica predictiva o IA para rutinas de entrenamiento.