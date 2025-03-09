# Escenarios de Calidad

## Escenario de Calidad 1

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC001     | Adecuación Funcional     | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
| Equipo de Validación Funcional     | Se identifican nuevas necesidades académicas (p. ej., cambio en los planes de estudio) que requieren adaptar funcionalidades existentes. | Módulo de Inscripción y Consulta de Notas        | Entorno de Producción     |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Se actualizan las funcionalidades para cubrir los nuevos requerimientos sin omitir los actuales; se realizan pruebas de aceptación para asegurar la completitud. | 100% de cobertura de las historias de usuario afectadas, con validación exitosa en pruebas de aceptación. |

---

## Escenario de Calidad 2

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC002     | Eficiencia de Desempeño    | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
| Dirección Académica y Equipo de Operaciones    | Pico de carga durante la inscripción de materias (por ejemplo, 300 usuarios concurrentes). |Servidor de Aplicaciones (Django) y Base de Datos MySQL        | Entorno de Producción, con balanceador de carga.    |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| El sistema responde en menos de 3 segundos para las operaciones críticas (inscripción, consulta de notas), sin que el uso de CPU o memoria exceda el 80%. | Tiempo de respuesta < 3 s en el 95% de las transacciones críticas y un consumo de CPU < 80% en picos de demanda. |

---

## Escenario de Calidad 3

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC003     | Compatibilidad     | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
| Equipo de Infraestructura / QA  | Acceso a la aplicación desde navegadores Safari y Chrome en sus últimas dos versiones. | Frontend (React)  | Navegadores Safari y Chrome en entorno productivo   |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| La interfaz se renderiza y funciona correctamente, sin errores de compatibilidad o pérdida de funcionalidades. | 100% de las pruebas de regresión y de usabilidad aprobadas en ambos navegadores (Safari, Chrome). |

---


## Escenario de Calidad 4

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC004     | Usabilidad    | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
| Usuarios Finales (Estudiantes, Profesores, Administradores) | Los usuarios requieren un flujo sencillo para completar sus tareas (inscripción, registro de calificaciones, etc.) con mínima capacitación. | Interfaz de Usuario (React) | Dispositivos de escritorio y móviles   |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Se implementan lineamientos de diseño responsivo y accesible (WCAG 2.1 AA). Las tareas principales se completan en menos de 3 clics/pasos. | ≥ 85% de satisfacción en encuestas de usabilidad y < 10% de incidencias reportadas en las pruebas de UX. |

---

## Escenario de Calidad 5

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC005     | Fiabilidad   | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
|Departamento de TI / Dirección Académica | Periodos críticos (publicación de calificaciones, cierre de matrículas) donde el sistema no puede fallar. | Servidor de Aplicaciones y Base de Datos. | Producción con alta disponibilidad  |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| El sistema permanece disponible al menos el 99,5% del tiempo, y ante fallas, se recupera en menos de 4 horas sin pérdida de datos. | Disponibilidad ≥ 99,5% y RTO (Recovery Time Objective) ≤ 4 horas. |

---

## Escenario de Calidad 6

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC006  |Seguridad   | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
|Equipo de Seguridad / Regulaciones de Protección de Datos. | Acceso no autorizado o intento de robo de credenciales y datos académicos. | Backend (Django), Base de Datos, API de Autenticación | Producción con HTTPS habilitado  |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Se bloquea el acceso no autorizado; se encriptan contraseñas y datos sensibles; se registra toda acción crítica en auditoría. | 0 incidentes de seguridad graves reportados en el periodo académico; cumplimiento con cifrado de contraseñas (hash + sal) y logs de auditoría activos |

---

## Escenario de Calidad 7

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC007    | Mantenibilidad   | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
| Equipo de Desarrollo / Dirección de TI | Se solicita una nueva funcionalidad (por ejemplo, añadir módulo de notificaciones) que implica cambios en el backend y frontend. | Código fuente (Django + React). | Desarrollo y Producción  |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Se implementa la nueva funcionalidad en un entorno de desarrollo con alta cobertura de pruebas (≥ 80%) y se despliega sin interrumpir el servicio más de 1 hora. | < 1 hora de downtime en producción, con 80% de cobertura en pruebas unitarias e integración de los módulos afectados. |

---

## Escenario de Calidad 8

| **ID**     | **Nombre**               | **Versión** |
|-----------|-------------------------|------------|
| EC008    |Portabilidad  | 1.0        |

| **Fuente**                        | **Estímulo**                                                                                  | **Artefacto**                                      | **Ambiente**              |
|------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|
|Equipo de Infraestructura / Dirección de TI| Necesidad de migrar la aplicación de un servidor Linux (Ubuntu) a un Windows Server sin cambios en el código fuente. | Código fuente, Contenedores Docker (opcional) |Entornos On-Premise o Cloud   |

| **Respuesta**                                                                                       | **Medida de Respuesta**                                                                                     |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| El sistema se implementa en la nueva plataforma en menos de 2 horas, sin requerir refactorizaciones extensas. | Migración completada en < 2 horas, con pruebas exitosas de las funcionalidades principales (inscripción, notas, etc.) en el nuevo entorno. |

---


