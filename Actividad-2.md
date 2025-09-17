##  Ejercicio 1 – Centro Médico  

| Nombre     | RF-001: Autenticación de usuarios |
|------------|-----------------------------------|
| **Resumen** | El sistema permitirá a pacientes, médicos y administradores autenticarse en la plataforma. |
| **Entradas** | Correo institucional, Contraseña |
| **Resultados** | Acceso validado al sistema según rol asignado. |

| Nombre     | RF-002: Gestión de reservas |
|------------|------------------------------|
| **Resumen** | El paciente podrá realizar, modificar o cancelar reservas de consultas médicas. |
| **Entradas** | Datos del paciente, especialidad, fecha, hora, médico asignado |
| **Resultados** | El sistema registra la reserva en la base de datos y actualiza la agenda del médico. |

| Nombre     | RF-003: Gestión de agenda médica |
|------------|----------------------------------|
| **Resumen** | Los médicos podrán configurar y administrar su disponibilidad en la plataforma. |
| **Entradas** | Horarios disponibles, bloqueos de agenda, especialidades |
| **Resultados** | La agenda queda actualizada en el sistema para que los pacientes puedan reservar. |

| Nombre     | RF-004: Control administrativo |
|------------|--------------------------------|
| **Resumen** | Los administradores podrán gestionar usuarios, roles y generar reportes del sistema. |
| **Entradas** | Datos de usuario, roles, parámetros de reporte |
| **Resultados** | Actualización de información en la base de datos y generación de reportes administrativos. |


##  Ejercicio 2 – Aplicación tipo Rappi/Uber Eats  

| Nombre     | RF-001: Autenticación de usuarios |
|------------|-----------------------------------|
| **Resumen** | El sistema permitirá a clientes, restaurantes y repartidores autenticarse en la aplicación. |
| **Entradas** | Correo, Contraseña, Rol |
| **Resultados** | Acceso otorgado al sistema con permisos según el rol. |

| Nombre     | RF-002: Gestión de pedidos |
|------------|-----------------------------|
| **Resumen** | Los usuarios podrán realizar pedidos y los restaurantes gestionarlos y actualizarlos. |
| **Entradas** | Cliente, restaurante, productos, cantidad, dirección de entrega |
| **Resultados** | Pedido registrado y visible en el sistema con estado actualizado. |

| Nombre     | RF-003: Sistema de pagos |
|------------|---------------------------|
| **Resumen** | El sistema permitirá a los usuarios realizar pagos en línea o en efectivo. |
| **Entradas** | Método de pago, datos de tarjeta o confirmación de efectivo |
| **Resultados** | Pago validado y reflejado en la base de datos. |

| Nombre     | RF-004: Integración con servicios externos |
|------------|--------------------------------------------|
| **Resumen** | El sistema se conectará con servicios externos como geolocalización, notificaciones y pasarelas de pago. |
| **Entradas** | Datos de API (ubicación, confirmación de transacción, mensajes push) |
| **Resultados** | Integración exitosa con los servicios externos. |

| Nombre     | RF-005: Gestión de entregas |
|------------|------------------------------|
| **Resumen** | El sistema asignará pedidos a repartidores y permitirá el seguimiento en tiempo real de la entrega. |
| **Entradas** | Datos del pedido, ubicación del repartidor, estado de entrega |
| **Resultados** | Pedido entregado y estado actualizado en el sistema. |


##  Ejercicio 3 – Biblioteca Escolar  

| Nombre     | RF-001: Gestión de usuarios |
|------------|------------------------------|
| **Resumen** | El sistema permitirá registrar, autenticar y administrar roles de estudiantes, profesores y bibliotecarios. |
| **Entradas** | Datos de usuario, credenciales, rol |
| **Resultados** | Usuario registrado o autenticado correctamente según permisos. |

| Nombre     | RF-002: Gestión del catálogo de biblioteca |
|------------|--------------------------------------------|
| **Resumen** | El sistema permitirá consultar, buscar y clasificar libros en el catálogo. |
| **Entradas** | Palabras clave, filtros de búsqueda, categorías |
| **Resultados** | Listado de libros actualizado según criterios de búsqueda. |

| Nombre     | RF-003: Gestión de préstamos y devoluciones |
|------------|---------------------------------------------|
| **Resumen** | El sistema permitirá registrar préstamos, controlar fechas y aplicar sanciones en caso de retraso. |
| **Entradas** | Datos del usuario, libro seleccionado, fecha de préstamo/devolución |
| **Resultados** | Préstamo o devolución registrada en la base de datos. |

| Nombre     | RF-004: Generación de reportes |
|------------|--------------------------------|
| **Resumen** | El sistema generará estadísticas de uso como libros más prestados y usuarios activos. |
| **Entradas** | Parámetros de reporte (fechas, categorías, usuarios) |
| **Resultados** | Reportes generados y disponibles para consulta. |

| Nombre     | RF-005: Acceso a la base de datos |
|------------|-----------------------------------|
| **Resumen** | El sistema garantizará la persistencia de usuarios, libros, préstamos e historial. |
| **Entradas** | Consultas SQL, transacciones de actualización o inserción |
| **Resultados** | Información almacenada y consultada de forma segura. |
