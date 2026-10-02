# 🏗️ Arquitectura y Diseño del Sistema

El sistema aplica una arquitectura orientada a objetos organizada en **4 capas principales**, promoviendo la separación de responsabilidades y la alta mantenibilidad.

---

## 🏛️ Patrón Arquitectónico en Capas

El flujo de información y responsabilidades entre las capas de la aplicación se estructura de la siguiente manera:

1. **Capa de Presentación (Interfaz de Usuario)**
   * **Tecnología:** React / HTML / CSS
   * **Responsabilidad:** Renderiza la interfaz gráfica con la que interactúa el usuario y gestiona la captura de eventos.
   * **Comunicación:** Envía peticiones `HTTP / REST API (JSON)` hacia la Capa Controlador.

2. **Capa Controlador (API Endpoints)**
   * **Tecnología:** Express Router
   * **Responsabilidad:** Recibe y procesa las solicitudes HTTP, gestiona el ruteo de la aplicación y valida los formatos de datos de entrada.
   * **Comunicación:** Invoca los servicios correspondientes según la lógica requerida.

3. **Capa Servicio (Lógica de Negocio)**
   * **Tecnología:** TypeScript / Programación Orientada a Objetos (POO)
   * **Responsabilidad:** Ejecuta las reglas del dominio (comprobación de cupos, validación de solapamientos, avance de niveles y asistencia).
   * **Comunicación:** Solicita las operaciones de lectura o escritura a la Capa Repositorio.

4. **Capa Repositorio (Persistencia y Datos)**
   * **Tecnología:** MySQL
   * **Responsabilidad:** Ejecuta las consultas SQL, Stored Procedures y Triggers requeridos para la gestión de datos.
   * **Comunicación:** Mantiene una conexión directa y segura con la Base de Datos.

---

## 📦 Descripción de Capas

1. **Controlador (`Controllers`):** Recibe las peticiones HTTP desde la interfaz web en React, valida el formato del *payload* de entrada y delega la ejecución a los servicios correspondientes.
2. **Servicio (`Services`):** Contiene las reglas de negocio del dominio (validación de cupos, reglas de avance de nivel, estado de asistencia).
3. **Repositorio (`Repositories`):** Encargado exclusivo de interactuar con la base de datos (consultas SQL, ejecución de Stored Procedures o Triggers).
4. **Modelo (`Models / Entities`):** Clases y tipos que representan las entidades del dominio en TypeScript.

---

## 🧬 Modelo de Clases y Orientación a Objetos

El dominio aplica herencia a partir de la entidad base `Usuario`:

* **`Usuario` (Clase Base):**
  * *Atributos:* `idUsuario`, `idPerfil`, `idSexo`, `nombres`, `primerApellido`, `segundoApellido`, `fechaNac`, `correo`, `passwordHash`, `telefono`, `celular`, `direccion`.
* **`Estudiante` (Hereda de `Usuario`):**
  * *Relaciones:* Múltiples inscripciones, historial de asistencias y evaluaciones de progreso.
* **`Profesor` (Hereda de `Usuario`):**
  * *Relaciones:* Asignación de sesiones de clase y registro de evaluaciones de progreso de estudiantes.

---

## ⚙️ Reglas de Negocio Clave

* **Validación de Perfil de Profesor:** Una sesión de clase solo puede ser asignada a usuarios cuyo perfil corresponda a `Profesor` (`idPerfil = 2`).
* **Anti-Solapamiento:** Un profesor no puede tener dos sesiones programadas cuya franja horaria se traslape el mismo día.
* **Control de Cupo Máximo:** No se permiten inscripciones en clases cuyo número de estudiantes activos alcance o supere el cupo máximo definido.