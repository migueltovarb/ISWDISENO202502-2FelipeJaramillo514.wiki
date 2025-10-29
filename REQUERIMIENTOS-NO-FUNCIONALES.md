# 🧩 Requerimientos No Funcionales (RNF)

| **ID** | **Nombre** | **Descripción detallada** |
|:--|:--|:--|
| **RNF-01** | **Disponibilidad del sistema** | El sistema debe estar disponible al menos el 99% del tiempo operativo, garantizando el acceso a las funcionalidades críticas (registro, consulta y gestión de notas) sin interrupciones significativas. |
| **RNF-02** | **Rendimiento y tiempo de respuesta** | El tiempo de respuesta ante cualquier solicitud del usuario (como consulta de notas o carga de estudiantes) no debe superar los 3 segundos bajo condiciones normales de carga. |
| **RNF-03** | **Escalabilidad** | El sistema debe permitir la incorporación de nuevas funcionalidades (como reportes o módulos de asistencia) sin afectar la estabilidad ni la estructura de datos existente. |
| **RNF-04** | **Mantenibilidad** | El código fuente debe estar organizado, documentado y modularizado, permitiendo actualizaciones o correcciones sin impacto negativo en otros módulos. |
| **RNF-05** | **Seguridad de la información** | El sistema debe implementar autenticación de usuarios mediante credenciales únicas y cifrar contraseñas antes de almacenarlas en la base de datos. |
| **RNF-06** | **Integridad de los datos** | No se debe permitir la modificación o eliminación accidental de datos. Todas las operaciones deben validar la consistencia antes de ejecutarse en la base de datos. |
| **RNF-07** | **Usabilidad** | La interfaz debe ser intuitiva, con navegación sencilla y lenguaje comprensible para usuarios con conocimientos básicos de informática. |
| **RNF-08** | **Compatibilidad** | El sistema debe poder ejecutarse en navegadores modernos (Chrome, Edge, Firefox) y ser accesible desde diferentes dispositivos con pantallas medianas o grandes. |
| **RNF-09** | **Portabilidad** | La aplicación debe poder desplegarse fácilmente en distintos entornos (local, servidor institucional o nube), con mínima configuración adicional. |
| **RNF-10** | **Confiabilidad** | El sistema debe garantizar que la información registrada no se pierda ante fallos, mediante respaldos automáticos o control de versiones en la base de datos. |
| **RNF-11** | **Trazabilidad** | Cada acción crítica (registro, actualización, eliminación) debe quedar registrada con información de usuario, fecha y hora para auditoría. |
| **RNF-12** | **Privacidad** | Solo usuarios autenticados deben poder acceder a los datos personales de estudiantes y docentes. La información debe tratarse conforme a la Ley de Protección de Datos. |
| **RNF-13** | **Interoperabilidad** | El sistema debe permitir exportar datos en formatos comunes (CSV, JSON o PDF) para facilitar la integración con otras plataformas académicas. |
| **RNF-14** | **Escalabilidad de datos** | La base de datos debe soportar el crecimiento de registros hasta al menos 50.000 estudiantes sin deterioro del rendimiento. |
| **RNF-15** | **Accesibilidad** | La interfaz debe cumplir criterios básicos de accesibilidad (uso de etiquetas ARIA, contraste de colores adecuado, soporte para teclado). |
| **RNF-16** | **Auditabilidad** | Debe existir un log de actividad que permita verificar el historial de operaciones realizadas por cada usuario administrador o docente. |
| **RNF-17** | **Recuperación ante fallos** | En caso de error o caída del sistema, este debe poder reiniciarse conservando los datos almacenados antes del evento. |
| **RNF-18** | **Internacionalización (i18n)** | El sistema debe estar preparado para soportar varios idiomas en el futuro, separando textos visibles del código principal. |
| **RNF-19** | **Documentación técnica** | El sistema debe contar con una guía técnica que describa la arquitectura, dependencias y procedimientos de despliegue. |
| **RNF-20** | **Eficiencia del almacenamiento** | Los datos deben almacenarse optimizando el uso de espacio en la base de datos, evitando redundancias mediante colecciones bien normalizadas en MongoDB. |
