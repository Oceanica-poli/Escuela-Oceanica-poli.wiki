# 🗄️ Modelo y Diseño de Base de Datos

La persistenia del sistema está modelada sobre una base de datos relacional (MySQL / Oracle XE) normalizada hasta la **Tercera Forma Normal (3FN)**.

---

## 📐 Esquema de Tablas (Diccionario de Datos)

### 👥 1. `Usuario_Oceanica`
Unifica a todos los actores del sistema (Administradores, Profesores y Estudiantes).
* `ID_Usuario` (PK, NUMBER): Identificador único.
* `ID_Perfil` (FK, NUMBER): Rol asignado (`1: Admin`, `2: Profesor`, `3: Estudiante`).
* `ID_Sexo` (FK, NUMBER): Catálogo de sexo.
* `Correo` (VARCHAR, UNIQUE): Correo electrónico del usuario.
* `Password_Hash` (VARCHAR): Hash de la contraseña.

---

### 🏊‍♂️ 2. `Clase_Oceanica` y `Sesion_Clase_Oceanica`
* **`Clase_Oceanica`:** Define la oferta académica (nombre del curso, nivel y cupo máximo).
* **`Sesion_Clase_Oceanica`:** Registra las clases con fecha y horario exactos (`Fecha`, `Hora_Inicio`, `Hora_Fin`, `ID_Profesor`, `Estado`).

---

### 📝 3. `Inscripcion_Oceanica`
Vincula un estudiante (`ID_Estudiante`) con una clase (`ID_Clase`).
* Estados permitidos: `Activa`, `Inactiva`, `Retirada`, `Pendiente`, `Completada`.
* Restricción única: Un estudiante no puede inscribirse dos veces a la misma clase.

---

### 📋 4. `Asistencia_Oceanica`
Registra la presencia por estudiante e inscripción en una sesión concreta.
* `Asistio`: `S` | `N`.
* `Motivo_Ausencia`: Texto descriptivo (obligatorio en caso de inasistencia).

---

### 📈 5. `Progreso_Oceanica` y `Habilidad_Oceanica`
* **`Habilidad_Oceanica`:** Catálogo de competencias asociadas a cada `Nivel_Oceanica`.
* **`Progreso_Oceanica`:** Evaluaciones periódicas del avance del estudiante por nivel.

---

### 🛡️ 6. `Auditoria_Oceanica`
Registra las transacciones clave (`INSERT`, `UPDATE`, `DELETE`) en el sistema con marca de tiempo y usuario.

---

## ⚡ Restricciones y Reglas en BD (Triggers)

* **`TRG_Validar_Perfil_Profesor`:** Verifica que el usuario asignado a una sesión tenga rol de Profesor.
* **`TRG_Validar_Perfil_Estudiante`:** Asegura que solo usuarios con rol Estudiante puedan inscribirse.
* **`TRG_Validar_Solapamiento`:** Impide traslapes de horario para un profesor en la misma fecha.
* **`TRG_Validar_Cupo`:** Garantiza que no se sobrepase el cupo máximo de una clase.