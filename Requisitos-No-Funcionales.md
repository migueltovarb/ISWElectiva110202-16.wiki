# 📌 Requisitos No Funcionales

En esta sección se detallan los requisitos no funcionales del sistema, organizados en tablas individuales para mayor claridad.

## 🔹 Requisito NF1: Adecuación Funcional

| **ID**   | NF1 |
|----------|-----|
| **Nombre** | Adecuación Funcional |
| **Descripción** | El sistema debe cubrir el 100% de los requerimientos funcionales y las historias de usuario definidas, sin omisiones ni inconsistencias, validándose mediante pruebas de aceptación que confirmen la completitud y pertinencia de las funcionalidades. |

---

## 🔹 Requisito NF2: Eficiencia de Desempeño

| **ID**   | NF2 |
|----------|-----|
| **Nombre** | Eficiencia de Desempeño |
| **Descripción** | Bajo condiciones de carga máxima (por ejemplo, 300 usuarios concurrentes), el sistema debe mantener un tiempo de respuesta inferior a 3 segundos en las operaciones críticas (inscripción de materias, consulta de calificaciones, etc.), sin que el uso de CPU o memoria supere el 80% de los recursos disponibles en el servidor. |

---

## 🔹 Requisito NF3: Compatibilidad

| **ID**   | NF3 |
|----------|-----|
| **Nombre** | Compatibilidad |
| **Descripción** | El sistema debe garantizar su correcta ejecución en los navegadores Safari y Chrome (en sus dos últimas versiones oficiales), asegurando la coexistencia con la infraestructura de la institución (por ejemplo, red interna, base de datos MySQL) y la interoperabilidad con las versiones establecidas de React y Django. |

---

## 🔹 Requisito NF4: Usabilidad

| **ID**   | NF4 |
|----------|-----|
| **Nombre** | Usabilidad |
| **Descripción** | El sistema debe cumplir con las pautas de accesibilidad (WCAG 2.1 nivel AA) y obtener al menos un 85% de satisfacción en pruebas de usabilidad realizadas con una muestra representativa de estudiantes, profesores y administradores. |

---

## 🔹 Requisito NF5: Fiabilidad

| **ID**   | NF5 |
|----------|-----|
| **Nombre** | Fiabilidad |
| **Descripción** | La aplicación debe presentar una disponibilidad mínima del 99,5% durante los periodos de operación académica, con un tiempo de recuperación ante fallas críticas no mayor a 4 horas y manteniendo la integridad de los datos ante caídas imprevistas. |

---

## 🔹 Requisito NF6: Seguridad

| **ID**   | NF6 |
|----------|-----|
| **Nombre** | Seguridad |
| **Descripción** | Todas las comunicaciones entre cliente y servidor deben realizarse a través de HTTPS, con cifrado robusto de contraseñas y control de acceso basado en roles (RBAC). Además, se registrarán en auditoría las acciones críticas (creación y modificación de usuarios, asignaciones, calificaciones), con el fin de detectar accesos no autorizados o comportamientos anómalos. |

---

## 🔹 Requisito NF7: Mantenibilidad

| **ID**   | NF7 |
|----------|-----|
| **Nombre** | Mantenibilidad |
| **Descripción** | El sistema debe desarrollar su arquitectura de manera modular, con un 80% de cobertura de pruebas unitarias y de integración, de modo que cualquier actualización o corrección de errores pueda realizarse sin interrumpir más de 1 hora los servicios académicos. |

---

## 🔹 Requisito NF8: Portabilidad

| **ID**   | NF8 |
|----------|-----|
| **Nombre** | Portabilidad |
| **Descripción** | El sistema debe poder desplegarse en entornos Linux (Ubuntu 20.04 o superior) y Windows Server 2019 sin cambios en el código fuente, permitiendo la migración entre dichos entornos en menos de 2 horas, con soporte para contenedores Docker. |
