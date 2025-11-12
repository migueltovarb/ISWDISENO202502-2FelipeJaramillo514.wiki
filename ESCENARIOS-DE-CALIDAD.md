
### ID: EC01 | Calidad: Disponibilidad | Versión: 1.0
| **Fuente** | Usuario o sistema externo |
|-------------|---------------------------|
| **Estímulo** | Intento de acceso en horario no laboral o durante mantenimiento. |
| **Artefacto** | Servidor de aplicación. |
| **Ambiente** | Operación normal o mantenimiento programado. |
| **Respuesta** | Mostrar mensaje de mantenimiento y restaurar servicio automáticamente. |
| **Medida de Respuesta** | 99.5% de disponibilidad mensual medida por monitoreo del sistema. |

---

### ID: EC02 | Calidad: Rendimiento | Versión: 1.0
| **Fuente** | Usuario autenticado |
|-------------|--------------------|
| **Estímulo** | Solicitud de consulta de notas o carga de datos. |
| **Artefacto** | API principal y base de datos. |
| **Ambiente** | Operación normal con carga promedio. |
| **Respuesta** | El sistema procesa la solicitud y muestra resultados en menos de 3 segundos. |
| **Medida de Respuesta** | Tiempo de respuesta ≤ 3 segundos en el 95% de las operaciones. |

---

### ID: EC03 | Calidad: Escalabilidad | Versión: 1.0
| **Fuente** | Desarrollador o administrador del sistema |
|-------------|-------------------------------------------|
| **Estímulo** | Solicitud de agregar un nuevo módulo funcional. |
| **Artefacto** | Código fuente y estructura de base de datos. |
| **Ambiente** | Entorno de pruebas o producción estable. |
| **Respuesta** | La nueva funcionalidad se integra sin afectar la estabilidad o rendimiento. |
| **Medida de Respuesta** | 0 errores de regresión tras la integración. |

---

### ID: EC04 | Calidad: Mantenibilidad | Versión: 1.0
| **Fuente** | Equipo de desarrollo |
|-------------|----------------------|
| **Estímulo** | Solicitud de corrección o actualización del código. |
| **Artefacto** | Repositorio del código fuente. |
| **Ambiente** | Desarrollo o mantenimiento planificado. |
| **Respuesta** | El cambio se implementa sin generar errores en otros módulos. |
| **Medida de Respuesta** | Tiempo promedio de corrección ≤ 1 hora por módulo. |

---

### ID: EC05 | Calidad: Seguridad | Versión: 1.0
| **Fuente** | Usuario o atacante potencial |
|-------------|------------------------------|
| **Estímulo** | Intento de autenticación o acceso a información sensible. |
| **Artefacto** | Módulo de login y base de datos. |
| **Ambiente** | Operación normal con usuarios registrados. |
| **Respuesta** | El sistema valida credenciales, cifra contraseñas y bloquea accesos no autorizados. |
| **Medida de Respuesta** | 100% de contraseñas cifradas y 0 accesos no autorizados detectados. |

---

### ID: EC06 | Calidad: Integridad de los datos | Versión: 1.0
| **Fuente** | Usuario o proceso interno |
|-------------|---------------------------|
| **Estímulo** | Intento de modificar o eliminar registros. |
| **Artefacto** | Base de datos MongoDB. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Se valida la consistencia antes de ejecutar la operación. |
| **Medida de Respuesta** | 0 registros inconsistentes tras pruebas de modificación. |

---

### ID: EC07 | Calidad: Usabilidad | Versión: 1.0
| **Fuente** | Usuario final |
|-------------|---------------|
| **Estímulo** | Navegación por el sistema o ejecución de tareas comunes. |
| **Artefacto** | Interfaz de usuario (frontend). |
| **Ambiente** | Sesión de uso normal. |
| **Respuesta** | El usuario realiza acciones sin requerir asistencia adicional. |
| **Medida de Respuesta** | ≥ 85% de satisfacción en pruebas de usabilidad. |

---

### ID: EC08 | Calidad: Compatibilidad | Versión: 1.0
| **Fuente** | Usuario final |
|-------------|---------------|
| **Estímulo** | Acceso al sistema desde diferentes navegadores. |
| **Artefacto** | Interfaz web y motor de renderizado. |
| **Ambiente** | Chrome, Edge y Firefox en versiones actuales. |
| **Respuesta** | El sistema se visualiza y ejecuta correctamente en todos los navegadores. |
| **Medida de Respuesta** | 100% de compatibilidad confirmada en navegadores modernos. |

---

### ID: EC09 | Calidad: Portabilidad | Versión: 1.0
| **Fuente** | Administrador del sistema |
|-------------|---------------------------|
| **Estímulo** | Despliegue del sistema en nuevo entorno. |
| **Artefacto** | Contenedores o scripts de instalación. |
| **Ambiente** | Local, servidor institucional o nube. |
| **Respuesta** | El sistema se despliega con mínima configuración adicional. |
| **Medida de Respuesta** | Instalación exitosa en al menos 3 entornos diferentes. |

---

### ID: EC10 | Calidad: Confiabilidad | Versión: 1.0
| **Fuente** | Usuario autenticado |
|-------------|--------------------|
| **Estímulo** | Falla o interrupción inesperada del sistema. |
| **Artefacto** | Servidor y base de datos. |
| **Ambiente** | Entorno de producción. |
| **Respuesta** | El sistema recupera la operación sin pérdida de información. |
| **Medida de Respuesta** | 0 pérdida de datos tras simulación de fallo. |

---

### ID: EC11 | Calidad: Trazabilidad | Versión: 1.0
| **Fuente** | Usuario autenticado (docente o administrador) |
|-------------|-----------------------------------------------|
| **Estímulo** | Ejecución de operación crítica (registro, actualización o eliminación). |
| **Artefacto** | Módulo de auditoría. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Se almacena registro de usuario, fecha y hora en cada acción. |
| **Medida de Respuesta** | 100% de operaciones críticas registradas correctamente. |

---

### ID: EC12 | Calidad: Privacidad | Versión: 1.0
| **Fuente** | Usuario no autenticado o atacante externo |
|-------------|------------------------------------------|
| **Estímulo** | Intento de acceder a datos personales sin autorización. |
| **Artefacto** | Control de acceso y base de datos. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Bloqueo inmediato del acceso y registro del intento. |
| **Medida de Respuesta** | 0 accesos no autorizados confirmados. |

---

### ID: EC13 | Calidad: Interoperabilidad | Versión: 1.0
| **Fuente** | Usuario o sistema externo |
|-------------|---------------------------|
| **Estímulo** | Solicitud de exportar datos a otros formatos. |
| **Artefacto** | Módulo de exportación. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Se generan archivos CSV, JSON o PDF sin errores. |
| **Medida de Respuesta** | 100% de exportaciones exitosas. |

---

### ID: EC14 | Calidad: Escalabilidad de datos | Versión: 1.0
| **Fuente** | Usuario o proceso de carga masiva |
|-------------|----------------------------------|
| **Estímulo** | Consulta o inserción de gran volumen de registros (≥ 50.000). |
| **Artefacto** | Base de datos MongoDB. |
| **Ambiente** | Carga alta controlada. |
| **Respuesta** | El sistema mantiene rendimiento estable. |
| **Medida de Respuesta** | Tiempo de respuesta ≤ 3 segundos. |

---

### ID: EC15 | Calidad: Accesibilidad | Versión: 1.0
| **Fuente** | Usuario con discapacidad visual o motora |
|-------------|------------------------------------------|
| **Estímulo** | Navegación mediante teclado o lector de pantalla. |
| **Artefacto** | Interfaz de usuario. |
| **Ambiente** | Navegador compatible con tecnologías asistivas. |
| **Respuesta** | El sistema cumple con criterios de accesibilidad ARIA y WCAG. |
| **Medida de Respuesta** | Cumplimiento ≥ 90% de pautas WCAG 2.1. |

---

### ID: EC16 | Calidad: Auditabilidad | Versión: 1.0
| **Fuente** | Administrador del sistema |
|-------------|---------------------------|
| **Estímulo** | Revisión de registros de actividad. |
| **Artefacto** | Módulo de logs. |
| **Ambiente** | Operación normal o revisión periódica. |
| **Respuesta** | Se accede al historial de operaciones sin alteraciones. |
| **Medida de Respuesta** | 100% de registros auditables disponibles. |

---

### ID: EC17 | Calidad: Recuperación ante fallos | Versión: 1.0
| **Fuente** | Sistema o administrador |
|-------------|------------------------|
| **Estímulo** | Falla inesperada o caída del sistema. |
| **Artefacto** | Servidor y base de datos. |
| **Ambiente** | Ejecución normal con backup activo. |
| **Respuesta** | Reinicio automático del sistema conservando los datos. |
| **Medida de Respuesta** | Tiempo máximo de recuperación ≤ 5 minutos. |

---

### ID: EC18 | Calidad: Eficiencia del almacenamiento | Versión: 1.0
| **Fuente** | Administrador o desarrollador |
|-------------|-------------------------------|
| **Estímulo** | Análisis de espacio y redundancia en la base de datos. |
| **Artefacto** | Estructura de colecciones MongoDB. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Los datos se almacenan de forma normalizada sin redundancias innecesarias. |
| **Medida de Respuesta** | Redundancia ≤ 5% en almacenamiento total. |

---
