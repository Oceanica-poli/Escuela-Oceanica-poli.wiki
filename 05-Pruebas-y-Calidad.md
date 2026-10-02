# 🧪 Plan de Pruebas y Control de Calidad

Para garantizar la confiabilidad y disponibilidad del sistema, se han establecido niveles de pruebas funcionales, unitarias e integrales.

---

## 📊 Matriz de Casos de Prueba

| ID | Módulo | Descripción del Test | Resultado Esperado |
| :---: | :--- | :--- | :--- |
| **CP-01** | Usuarios | Registro de usuario con correo ya existente. | Sistema rechaza la solicitud notificando duplicidad (`UQ_Usuario_Correo`). |
| **CP-02** | Clases | Programación de sesión para un profesor con horario solapado. | El Trigger `TRG_Validar_Solapamiento` bloquea la inserción. |
| **CP-03** | Inscripciones | Inscripción de estudiante en clase con cupo lleno. | El Trigger `TRG_Validar_Cupo` cancela la transacción. |
| **CP-04** | Asistencia | Marcar asistencia 'N' sin motivo de ausencia. | Rechazo por restricción `CK_Asis_Motivo`. |
| **CP-05** | Reportes | Exportación de historial académico. | Generación correcta del documento PDF con consolidados. |

---

## 🛡️ Criterios de Aceptación

1. **Integridad de Datos:** Garantizada mediante el cumplimiento de restricciones de Claves Primarias, Foráneas y Únicas en base de datos.
2. **Validación de Roles:** Ningún usuario puede acceder a módulos ajenos a su perfil asignado.
3. **Auditoría:** Todas las acciones críticas quedan almacenadas en `Auditoria_Oceanica`.