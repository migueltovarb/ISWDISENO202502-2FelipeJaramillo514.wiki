#  Requerimientos Funcionales  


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
| **RNF-18** | **Internacionalización (i18n)** | El sistema debe estar preparado para soportar varios idiomas en el futuro, separando textos visibles del código principal. |
| **RNF-19** | **Documentación técnica** | El sistema debe contar con una guía técnica que describa la arquitectura, dependencias y procedimientos de despliegue. |
| **RNF-20** | **Eficiencia del almacenamiento** | Los datos deben almacenarse optimizando el uso de espacio en la base de datos, evitando redundancias mediante colecciones bien normalizadas en MongoDB. |



#  Historias de Usuario (HU)

| **ID** | **Como (rol)** | **Quiero (necesidad o acción)** | **Para (propósito o beneficio)** | **Criterios de aceptación** |
|:--|:--|:--|:--|:--|
| **HU-01** | Administrador | Registrar nuevos estudiantes en el sistema | Mantener actualizada la base de datos de alumnos matriculados | Debe permitir ingresar nombres, apellidos, documento, programa y semestre; validar duplicados y confirmar el registro exitoso. |
| **HU-02** | Administrador | Registrar docentes con sus respectivas asignaturas | Asignar correctamente cada curso y facilitar la gestión de calificaciones | El sistema debe permitir asociar un docente a una o varias materias y verificar que no se repitan asignaciones. |
| **HU-03** | Docente | Registrar calificaciones de los estudiantes por asignatura | Llevar el control de notas de forma organizada y precisa | Debe permitir ingresar notas parciales y definitivas, con validación de rangos (0.0 a 5.0) y confirmación antes de guardar. |
| **HU-04** | Docente | Modificar o actualizar notas previamente registradas | Corregir errores o cambios en evaluaciones | El sistema debe permitir la edición solo al docente asignado y registrar un historial de cambios. |
| **HU-05** | Administrador | Crear, editar y eliminar asignaturas | Mantener actualizada la oferta académica de la institución | El sistema debe permitir CRUD completo de asignaturas con validación de nombres únicos y créditos académicos. |
| **HU-06** | Estudiante | Consultar mis calificaciones de cada semestre | Conocer mi rendimiento académico | El sistema debe mostrar las notas por materia y promedio ponderado del semestre actual y anteriores. |
| **HU-07** | Estudiante | Descargar mis reportes académicos en formato PDF | Tener un respaldo oficial de mis calificaciones | Debe generar el reporte con datos del estudiante, semestre, asignaturas y calificaciones con encabezado institucional. |
| **HU-08** | Administrador | Generar reportes consolidados por curso, programa o docente | Facilitar la supervisión y control académico general | El sistema debe ofrecer filtros por semestre, programa y docente; generar gráficos o tablas con estadísticas. |
| **HU-09** | Docente | Visualizar la lista de estudiantes matriculados en mi materia | Gestionar asistencia y calificaciones fácilmente | Debe mostrar nombre, documento y correo institucional, con opción de exportar la lista. |
| **HU-10** | Administrador | Gestionar usuarios del sistema (crear, editar, eliminar) | Controlar los accesos y roles del sistema | El sistema debe distinguir entre roles (administrador, docente, estudiante) y validar credenciales al iniciar sesión. |
| **HU-11** | Administrador | Realizar copias de seguridad automáticas de la base de datos | Evitar la pérdida de información crítica | El sistema debe ejecutar respaldos periódicos en un repositorio seguro. |
| **HU-12** | Administrador | Auditar acciones de los usuarios | Garantizar la trazabilidad de cambios en el sistema | Cada acción debe registrarse con usuario, rol, fecha y tipo de operación. |
| **HU-13** | Docente | Ingresar observaciones cualitativas sobre el desempeño del estudiante | Complementar las notas con información descriptiva | Debe permitir comentarios asociados a cada estudiante y materia. |
| **HU-14** | Estudiante | Actualizar mis datos personales (correo o número telefónico) | Mantener mi información de contacto actualizada | El sistema debe validar los datos antes de actualizarlos y confirmar el cambio exitoso. |
| **HU-15** | Administrador | Configurar parámetros académicos (periodos, ponderaciones, escalas de notas) | Adaptar el sistema a la reglamentación institucional | Debe permitir definir el rango de notas, porcentajes de evaluación y periodo activo. |
| **HU-16** | Docente | Visualizar estadísticas de rendimiento por curso | Evaluar el desempeño general de mis estudiantes | Debe mostrar promedios, desviación estándar y porcentaje de aprobados por materia. |
| **HU-17** | Estudiante | Recibir notificaciones sobre cambios en calificaciones o periodos | Estar al tanto de modificaciones importantes | El sistema debe enviar alertas automáticas al correo institucional o panel interno. |
| **HU-18** | Administrador | Controlar el acceso concurrente y la seguridad de sesiones | Evitar uso indebido o robo de credenciales | El sistema debe cerrar sesiones inactivas y restringir acceso desde múltiples dispositivos simultáneos. |
| **HU-19** | Administrador | Integrar el sistema con otras plataformas académicas | Permitir interoperabilidad con sistemas externos | Debe poder exportar e importar datos en formatos CSV o JSON. |
| **HU-20** | Administrador | Generar reportes históricos de rendimiento institucional | Analizar tendencias académicas a largo plazo | Debe incluir filtros por año, programa y nivel académico, con gráficos de tendencia. |
