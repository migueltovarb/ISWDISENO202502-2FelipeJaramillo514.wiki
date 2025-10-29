# Historia de Usuario HU-01

---

| **HU-01 - Registro de estudiantes** |
|-------------------------------------|
| **Como:** Administrador |
| **Quiero:** Registrar nuevos estudiantes en el sistema |
| **Para:** Mantener actualizada la base de datos de alumnos matriculados |
| **Criterios de aceptación:** |
| - Permite ingresar nombres, apellidos, documento, programa y semestre.<br>- Valida duplicados.<br>- Confirma el registro exitoso. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu1.png) |

# Historia de Usuario HU-02

| **HU-02 - Registro de docentes** |
|----------------------------------|
| **Como:** Administrador |
| **Quiero:** Registrar docentes con sus respectivas asignaturas |
| **Para:** Asignar correctamente cada curso y facilitar la gestión de calificaciones |
| **Criterios de aceptación:** |
| - Permite asociar un docente a una o varias materias.<br>- Verifica que no se repitan asignaciones. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu2.png) |

# Historia de Usuario HU-03

| **HU-03 - Registro de calificaciones** |
|----------------------------------------|
| **Como:** Docente |
| **Quiero:** Registrar calificaciones de los estudiantes por asignatura |
| **Para:** Llevar el control de notas de forma organizada y precisa |
| **Criterios de aceptación:** |
| - Permite ingresar notas parciales y definitivas.<br>- Valida el rango (0.0 a 5.0).<br>- Confirma antes de guardar. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu3.png)|

# Historia de Usuario HU-04

| **HU-04 - Modificación de notas** |
|-----------------------------------|
| **Como:** Docente |
| **Quiero:** Modificar o actualizar notas previamente registradas |
| **Para:** Corregir errores o cambios en evaluaciones |
| **Criterios de aceptación:** |
| - Solo el docente asignado puede editar.<br>- Se registra el historial de cambios. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu4.png) |

# Historia de Usuario HU-05

| **HU-05 - Gestión de asignaturas** |
|------------------------------------|
| **Como:** Administrador |
| **Quiero:** Crear, editar y eliminar asignaturas |
| **Para:** Mantener actualizada la oferta académica |
| **Criterios de aceptación:** |
| - CRUD completo.<br>- Valida nombres únicos y créditos. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu5.png) |

# Historia de Usuario HU-06

| **HU-06 - Consulta de notas (estudiante)** |
|--------------------------------------------|
| **Como:** Estudiante |
| **Quiero:** Consultar mis calificaciones de cada semestre |
| **Para:** Conocer mi rendimiento académico |
| **Criterios de aceptación:** |
| - Muestra notas por materia.<br>- Calcula promedio del semestre. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu6.png)|

# Historia de Usuario HU-07

| **HU-07 - Reporte en PDF** |
|-----------------------------|
| **Como:** Estudiante |
| **Quiero:** Descargar mis reportes académicos |
| **Para:** Tener un respaldo oficial de mis calificaciones |
| **Criterios de aceptación:** |
| - Genera PDF con logo institucional.<br>- Incluye semestre, materias y notas. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu7.png)|

# Historia de Usuario HU-08

| **HU-08 - Recuperación de contraseña** |
|----------------------------------------|
| **Como:** Usuario |
| **Quiero:** Recuperar mi contraseña mediante correo electrónico |
| **Para:** Restablecer mi acceso en caso de olvido |
| **Criterios de aceptación:** |
| - Envía enlace de recuperación.<br>- Valida el token temporal. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu8.png) |

# Historia de Usuario HU-09

| **HU-09 - Login de usuario** |
|-------------------------------|
| **Como:** Usuario del sistema |
| **Quiero:** Iniciar sesión con mis credenciales |
| **Para:** Acceder a las funcionalidades según mi rol |
| **Criterios de aceptación:** |
| - Valida usuario y contraseña.<br>- Redirige al panel correspondiente. |
| **🖼 Mockup:** 
![](https://github.com/migueltovarb/ISWDISENO202502-2FelipeJaramillo514/blob/main/mockups/hu9.png)|

# Historia de Usuario HU-10

| **HU-10 - Panel administrativo** |
|----------------------------------|
| **Como:** Administrador |
| **Quiero:** Visualizar un panel de control con métricas del sistema |
| **Para:** Tomar decisiones sobre la gestión académica |
| **Criterios de aceptación:** |
| - Muestra número de estudiantes, docentes y asignaturas activas.<br>- Permite acceso rápido a módulos. |
| **🖼 Mockup:** 
![]()|

# Historia de Usuario HU-11

| **HU-11 - Búsqueda avanzada de estudiantes** |
|----------------------------------------------|
| **Como:** Administrador |
| **Quiero:** Buscar estudiantes por nombre, documento o programa |
| **Para:** Agilizar la localización de registros |
| **Criterios de aceptación:** |
| - Muestra resultados parciales mientras se escribe.<br>- Permite filtros combinados. |
| **🖼 Mockup:** <br>![Mockup HU-11](mockups/HU-11.png) |

# Historia de Usuario HU-12

| **HU-12 - Gestión de roles de usuario** |
|-----------------------------------------|
| **Como:** Administrador |
| **Quiero:** Asignar y modificar roles (docente, estudiante, admin) |
| **Para:** Controlar los permisos de acceso a las funcionalidades |
| **Criterios de aceptación:** |
| - Solo el administrador puede modificar roles.<br>- Cambios reflejados en el login. |
| **🖼 Mockup:** <br>![Mockup HU-12](mockups/HU-12.png) |

# Historia de Usuario HU-13

| **HU-13 - Historial académico del estudiante** |
|------------------------------------------------|
| **Como:** Estudiante |
| **Quiero:** Consultar mi historial completo de materias y notas |
| **Para:** Tener una visión global de mi progreso académico |
| **Criterios de aceptación:** |
| - Muestra todas las materias cursadas por semestre.<br>- Permite exportar en PDF. |
| **🖼 Mockup:** <br>![Mockup HU-13](mockups/HU-13.png) |

# Historia de Usuario HU-14

| **HU-14 - Filtrado de notas por curso o semestre** |
|----------------------------------------------------|
| **Como:** Docente |
| **Quiero:** Filtrar las notas según curso o semestre |
| **Para:** Facilitar la revisión y exportación de resultados |
| **Criterios de aceptación:** |
| - Permite seleccionar curso o semestre.<br>- Filtra dinámicamente los resultados. |
| **🖼 Mockup:** <br>![Mockup HU-14](mockups/HU-14.png) |

# Historia de Usuario HU-15

| **HU-15 - Notificaciones internas** |
|-------------------------------------|
| **Como:** Usuario |
| **Quiero:** Recibir notificaciones del sistema sobre cambios importantes |
| **Para:** Mantenerme informado de actualizaciones o resultados |
| **Criterios de aceptación:** |
| - Notifica cambios en notas, asignaturas o credenciales.<br>- Muestra alertas dentro del panel. |
| **🖼 Mockup:** <br>![Mockup HU-15](mockups/HU-15.png) |

---
