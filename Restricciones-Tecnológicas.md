# 🚀 Restricciones Tecnológicas

En esta sección se describen las restricciones tecnológicas establecidas para el desarrollo del proyecto.

## 📌 Restricción 1

| **Descripción de la restricción** | Construccion de las interfaces de usuario con React |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Usuario que expresa esta restricción** | Equipo de Desarrollo / Arquitecto de la Aplicación |
| **Justificación para la restricción** | React permite un desarrollo ágil y modular, lo que facilita la escalabilidad y el mantenimiento de la interfaz. |

## 📌 Restricción 2

| **Descripción de la restricción** | El backend de la aplicación se implementará con Django. |
|------------------------------------|----------------------------------------|
| **Usuario que expresa esta restricción** | Equipo de Desarrollo / Arquitecto de la Aplicación.|
| **Justificación para la restricción** |Django facilita la implementación de lógica de negocio compleja, provee un sistema integrado de administración y cuenta con características de seguridad integradas, lo que es esencial para la protección de la información académica y personal. |

## 📌 Restricción 3

| **Descripción de la restricción** | La persistencia de datos se gestionará a través de una base de datos relacional MySQL. |
|------------------------------------|----------------------------------------|
| **Usuario que expresa esta restricción** | Administrador de Base de Datos / Equipo de Desarrollo.|
| **Justificación para la restricción** |MySQL es un sistema de gestión de bases de datos confiable, ampliamente utilizado y de alto rendimiento, que se integra de manera óptima con Django mediante su ORM, garantizando la integridad y eficiencia en la gestión de la información.|

## 📌 Restricción 4

| **Descripción de la restricción** | La aplicación debe ser compatible con los principales navegadores (Chrome, Safari) |
|------------------------------------|----------------------------------------|
| **Usuario que expresa esta restricción** | Equipo de QA / Usuarios Finales|
| **Justificación para la restricción** | Garantiza que todos los usuarios, sin importar el navegador que utilicen, puedan acceder y utilizar la aplicación de manera efectiva, mejorando la adopción y la experiencia de usuario.|

## 📌 Restricción 5

| **Descripción de la restricción** | Comunicacion entre el cliente y el servidor a través de conexiones seguras (HTTPS).|
|------------------------------------|----------------------------------------|
| **Usuario que expresa esta restricción** | Administrador de Seguridad / Equipo de Desarrollo.|
| **Justificación para la restricción** | HTTPS garantiza que los datos (como credenciales, calificaciones y datos personales) se transmitan de forma encriptada, reduciendo el riesgo de interceptación y asegurando la confidencialidad e integridad de la información.|

## 📌 Restricción 6

| **Descripción de la restricción** | La aplicación debe ser responsive, adaptándose de manera óptima a dispositivos móviles, tabletas y escritorio |
|------------------------------------|----------------------------------------|
| **Usuario que expresa esta restricción** | Usuarios Finales / Equipo de UX. |
| **Justificación para la restricción** | Garantizar la adaptabilidad y accesibilidad mejora la experiencia de usuario y permite que la aplicación sea utilizada por personas con diferentes capacidades y en distintos entornos, ampliando su alcance y efectividad. |

## 📌 Restricción 7

| **Descripción de la restricción** |El sistema debe implementar mecanismos robustos de autenticación y autorización y cifrado de datos sensibles. |
|------------------------------------|----------------------------------------|
| **Usuario que expresa esta restricción** | Líder Técnico / Equipo de Arquitectura |
| **Justificación para la restricción** | La aplicación manejará datos personales y académicos que requieren altos estándares de confidencialidad e integridad. El uso de mecanismos robustos de autenticación (JWT) y cifrado de datos sensibles, asegura la protección contra accesos no autorizados y previene vulnerabilidades críticas, a la vez que cumple con normativas de protección de datos vigentes |
