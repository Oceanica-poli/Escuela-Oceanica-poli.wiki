# 🚀 Despliegue y Mantenimiento

Este documento describe la arquitectura de despliegue en servidor host y las políticas de mantenimiento continuo para el **Sistema Oceánica**.

---

## 🌐 Entorno de Despliegue

La infraestructura del sistema está distribuida en tres niveles integrados de forma secuencial:

* **1. Cliente / Navegador Web:**
  * **Acceso:** El usuario final accede a través de protocolo seguro `HTTPS`.
  * **Interacción:** Renderiza el frontend de la aplicación web y procesa las acciones del usuario.

* **2. Servidor Web y Aplicación (Frontend & Backend):**
  * **Host Web Frontend:** Servidor cargado con el *Build* de producción de la interfaz construida en React.
  * **Servidor Node.js (API Express):** Procesa las peticiones `API Fetch (JSON)` enviadas desde el frontend, aplicando autenticación y controladores.

* **3. Servidor de Base de Datos (Persistencia):**
  * **Motor de BD:** Servicio MySQL ejecutándose en el servidor host.
  * **Interconexión:** Comunicado directamente con la API mediante protocolo interno de base de datos para ejecutar transacciones y persistencia.

---

## 🛠️ Pasos para Instalación Local / Entorno Servidor

1. **Base de Datos:**
   * Ejecutar el script `OCEANICA_SCRIPT_V2.sql` en la instancia MySQL para crear esquemas, secuencias, tablas, constraints e índices.
2. **Backend (Node.js & Express):**
   ```bash
   cd backend
   npm install
   npm run build
   npm start