# REQUERIMIENTOS FUNCIONALES
| **ID** | **Requerimiento Funcional (RF)** | **Descripción** |
|:--:|:--|:--|
| **RF01** | **Gestión de Usuarios (Administrador, Docente y Estudiante)** | El sistema deberá permitir el registro, autenticación y gestión de distintos roles de usuario (Administrador, Docente y Estudiante), garantizando que cada uno tenga permisos específicos. El Administrador podrá crear y eliminar usuarios, mientras que los Docentes y Estudiantes solo podrán modificar su información personal básica. |
| **RF02** | **Gestión de Estudiantes** | El sistema deberá permitir registrar nuevos estudiantes con datos personales (nombre, apellido, identificación, fecha de nacimiento, correo, teléfono, dirección, programa académico y semestre). También deberá permitir editar, consultar y eliminar registros. |
| **RF03** | **Gestión de Docentes** | El sistema deberá permitir al administrador registrar docentes con su información profesional (nombre, identificación, área, correo institucional, asignaturas a cargo). Los docentes podrán actualizar su perfil y visualizar los grupos o cursos que dictan. |
| **RF04** | **Gestión de Asignaturas** | El sistema deberá permitir crear, modificar, eliminar y consultar asignaturas. Cada asignatura incluirá código, nombre, descripción, número de créditos, prerrequisitos y docente asignado. |
| **RF05** | **Gestión de Grupos o Cursos** | El sistema deberá permitir crear grupos asociados a cada asignatura, definiendo horario, aula, docente y lista de estudiantes inscritos. Los docentes podrán gestionar la matrícula de los estudiantes en sus grupos. |
| **RF06** | **Gestión de Inscripciones y Matrículas** | El sistema deberá permitir que los estudiantes se inscriban en asignaturas disponibles según su programa y semestre. El administrador podrá aprobar, rechazar o modificar dichas inscripciones. |
| **RF07** | **Gestión de Evaluaciones y Actividades** | El docente podrá crear diferentes tipos de evaluaciones (exámenes, talleres, proyectos, participación, etc.), definiendo ponderaciones, fechas y descripciones. El sistema deberá registrar los resultados individuales de los estudiantes. |
| **RF08** | **Registro y Cálculo de Notas** | El sistema deberá permitir al docente ingresar las calificaciones de cada estudiante por evaluación. Deberá calcular automáticamente la nota final de la asignatura en base a las ponderaciones establecidas. |
| **RF09** | **Control de Estados Académicos** | El sistema deberá determinar automáticamente el estado académico del estudiante en cada materia (Aprobado, Reprobado o Pendiente), con base en las notas obtenidas y la nota mínima aprobatoria configurada por el administrador. |
| **RF10** | **Generación de Reportes Académicos** | El sistema deberá generar reportes en formato PDF o Excel con el rendimiento académico de los estudiantes (por grupo, por asignatura o por semestre). Los reportes podrán ser filtrados por curso, docente, rango de fechas o promedios. |
| **RF11** | **Historial Académico del Estudiante** | El sistema deberá permitir a los estudiantes y docentes visualizar el historial académico completo, mostrando las materias cursadas, las notas finales, los créditos obtenidos y el promedio acumulado. |
| **RF12** | **Gestión de Asistencias** | El docente podrá registrar la asistencia de los estudiantes por cada clase o sesión. El sistema deberá permitir visualizar reportes de asistencia con porcentajes y alertas por inasistencias reiteradas. |
| **RF13** | **Notificaciones y Alertas Automatizadas** | El sistema deberá enviar notificaciones automáticas (por correo o panel interno) a los estudiantes cuando haya nuevas calificaciones, recordatorios de evaluación, cambios de horario o bajo rendimiento académico. |
| **RF14** | **Panel de Control Personalizado por Rol** | Cada usuario deberá contar con un panel o dashboard personalizado: los estudiantes visualizarán su progreso, los docentes verán las clases y pendientes, y el administrador observará indicadores globales del sistema (número de usuarios, rendimiento promedio, etc.). |
| **RF15** | **Gestión de Seguridad y Auditoría** | El sistema deberá mantener un registro de todas las acciones relevantes (inicio de sesión, creación, modificación y eliminación de registros), garantizando trazabilidad y control de seguridad sobre los datos académicos. |

---

#  Requerimientos No Funcionales (RNF)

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
| **RNF-18** | **Eficiencia del almacenamiento** | Los datos deben almacenarse optimizando el uso de espacio en la base de datos, evitando redundancias mediante colecciones bien normalizadas en MongoDB. |
