
---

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
| **Fuente** | Usuario autenticado. |
| **Estímulo** | Solicitud de consulta de notas o carga de estudiantes. |
| **Artefacto** | API principal y base de datos. |
| **Ambiente** | Carga normal de usuarios concurrentes. |
| **Respuesta** | El sistema responde en menos de 3 segundos. |
| **Medida de Respuesta** | Tiempo promedio de respuesta ≤ 3s en 95% de las solicitudes. |

---

### ID: EC03 | Calidad: Escalabilidad | Versión: 1.0
| **Fuente** | Desarrollador o administrador del sistema. |
| **Estímulo** | Integración de un nuevo módulo o funcionalidad. |
| **Artefacto** | Código fuente y estructura de datos. |
| **Ambiente** | Sistema en producción o entorno de pruebas. |
| **Respuesta** | El sistema incorpora la nueva función sin afectar la estabilidad. |
| **Medida de Respuesta** | 0 errores de regresión tras actualización. |

---

### ID: EC04 | Calidad: Mantenibilidad | Versión: 1.0
| **Fuente** | Equipo de desarrollo. |
| **Estímulo** | Solicitud de corrección o mejora del código. |
| **Artefacto** | Repositorio del código fuente. |
| **Ambiente** | Desarrollo o mantenimiento planificado. |
| **Respuesta** | El cambio se realiza sin afectar módulos relacionados. |
| **Medida de Respuesta** | Tiempo medio de corrección ≤ 1 hora por módulo. |

---

### ID: EC05 | Calidad: Seguridad | Versión: 1.0
| **Fuente** | Usuario o atacante potencial. |
| **Estímulo** | Intento de autenticación o acceso a datos sensibles. |
| **Artefacto** | Módulo de login y base de datos. |
| **Ambiente** | Operación normal con autenticación activa. |
| **Respuesta** | Se valida la identidad del usuario y las contraseñas se cifran. |
| **Medida de Respuesta** | 100% de contraseñas cifradas y 0 accesos no autorizados. |

---

### ID: EC06 | Calidad: Integridad de datos | Versión: 1.0
| **Fuente** | Usuario o proceso interno. |
| **Estímulo** | Intento de modificar o eliminar registros. |
| **Artefacto** | Base de datos MongoDB. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Se valida la consistencia antes de ejecutar la operación. |
| **Medida de Respuesta** | 0 registros inconsistentes detectados tras operación. |

---

### ID: EC07 | Calidad: Usabilidad | Versión: 1.0
| **Fuente** | Usuario final. |
| **Estímulo** | Navegación por la interfaz principal. |
| **Artefacto** | Interfaz de usuario (frontend). |
| **Ambiente** | Sesión de uso normal. |
| **Respuesta** | El usuario realiza tareas sin requerir soporte adicional. |
| **Medida de Respuesta** | ≥ 85% de satisfacción en pruebas de usabilidad. |

---

### ID: EC08 | Calidad: Compatibilidad | Versión: 1.0
| **Fuente** | Usuario final. |
| **Estímulo** | Acceso al sistema desde diferentes navegadores. |
| **Artefacto** | Frontend y motor de renderizado. |
| **Ambiente** | Chrome, Firefox y Edge. |
| **Respuesta** | El sistema se visualiza y funciona correctamente en todos los navegadores. |
| **Medida de Respuesta** | 100% de compatibilidad comprobada en navegadores modernos. |

---

### ID: EC09 | Calidad: Portabilidad | Versión: 1.0
| **Fuente** | Administrador del sistema. |
| **Estímulo** | Despliegue del sistema en nuevo entorno. |
| **Artefacto** | Contenedores y scripts de despliegue. |
| **Ambiente** | Entornos local, servidor institucional y nube. |
| **Respuesta** | El sistema se ejecuta correctamente con mínima configuración adicional. |
| **Medida de Respuesta** | Instalación exitosa en ≥ 3 entornos distintos. |

---

### ID: EC10 | Calidad: Confiabilidad | Versión: 1.0
| **Fuente** | Usuario autenticado. |
| **Estímulo** | Interrupción o falla inesperada del sistema. |
| **Artefacto** | Servidor de aplicación y base de datos. |
| **Ambiente** | Ejecución en entorno de producción. |
| **Respuesta** | Los datos se conservan tras el reinicio del sistema. |
| **Medida de Respuesta** | 0 pérdida de datos tras simulación de fallo. |

---

### ID: EC11 | Calidad: Trazabilidad | Versión: 1.0
| **Fuente** | Usuario autenticado (docente o administrador). |
| **Estímulo** | Realización de operación crítica (crear, actualizar o eliminar registro). |
| **Artefacto** | Módulo de auditoría y logs. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Se registra usuario, fecha y hora de la acción. |
| **Medida de Respuesta** | 100% de operaciones críticas registradas. |

---

### ID: EC12 | Calidad: Privacidad | Versión: 1.0
| **Fuente** | Usuario o atacante externo. |
| **Estímulo** | Intento de acceder a información personal sin autenticación. |
| **Artefacto** | Control de acceso y base de datos. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Bloqueo del acceso y registro del intento no autorizado. |
| **Medida de Respuesta** | 0 accesos no autorizados confirmados. |

---

### ID: EC13 | Calidad: Interoperabilidad | Versión: 1.0
| **Fuente** | Usuario o sistema externo. |
| **Estímulo** | Solicitud de exportar datos en formatos estándar. |
| **Artefacto** | Módulo de exportación. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Se generan correctamente archivos CSV, JSON o PDF. |
| **Medida de Respuesta** | 100% de archivos exportados sin errores. |

---

### ID: EC14 | Calidad: Escalabilidad de datos | Versión: 1.0
| **Fuente** | Usuario o proceso de carga masiva. |
| **Estímulo** | Inserción o consulta de más de 50.000 registros. |
| **Artefacto** | Base de datos MongoDB. |
| **Ambiente** | Operación con carga alta de datos. |
| **Respuesta** | El sistema mantiene rendimiento estable. |
| **Medida de Respuesta** | Tiempo de respuesta ≤ 3s con 50.000 registros. |

---

### ID: EC15 | Calidad: Accesibilidad | Versión: 1.0
| **Fuente** | Usuario con discapacidad visual o motora. |
| **Estímulo** | Navegación por el sistema utilizando teclado o lector de pantalla. |
| **Artefacto** | Interfaz de usuario. |
| **Ambiente** | Navegador compatible con tecnologías asistivas. |
| **Respuesta** | La interfaz es navegable mediante teclado y etiquetas ARIA. |
| **Medida de Respuesta** | Cumplimiento ≥ 90% de pautas WCAG 2.1 nivel AA. |

---

### ID: EC16 | Calidad: Auditabilidad | Versión: 1.0
| **Fuente** | Administrador del sistema. |
| **Estímulo** | Revisión de logs o auditoría interna. |
| **Artefacto** | Módulo de registros de actividad. |
| **Ambiente** | Operación normal o revisión periódica. |
| **Respuesta** | Se puede verificar el historial completo de operaciones. |
| **Medida de Respuesta** | 100% de logs auditables y disponibles. |

---

### ID: EC17 | Calidad: Recuperación ante fallos | Versión: 1.0
| **Fuente** | Sistema o administrador. |
| **Estímulo** | Falla o caída inesperada del sistema. |
| **Artefacto** | Servidor y base de datos. |
| **Ambiente** | Condición de error o reinicio. |
| **Respuesta** | El sistema se reinicia automáticamente conservando los datos previos. |
| **Medida de Respuesta** | Tiempo de recuperación ≤ 5 minutos. |

---

### ID: EC18 | Calidad: Eficiencia del almacenamiento | Versión: 1.0
| **Fuente** | Administrador o desarrollador. |
| **Estímulo** | Análisis de estructura y tamaño de la base de datos. |
| **Artefacto** | Esquema de colecciones MongoDB. |
| **Ambiente** | Operación normal. |
| **Respuesta** | Los datos se almacenan sin redundancia, optimizando el espacio. |
| **Medida de Respuesta** | Redundancia ≤ 5% en análisis de almacenamiento. |

---
