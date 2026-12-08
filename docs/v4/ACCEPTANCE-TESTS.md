# D-TERRITORIO 4.0 — Pruebas de aceptación
Versión 0.1 · 08-12-2026. Todos los casos son sintéticos. P0 = bloquea producción; P1 = funcionalidad que debe verificarse antes de declarar el alcance completo.

## P0 — Aislamiento SaaS y seguridad
- SEC-01: sin sesión no se puede leer/escribir documentos, imágenes, reportes ni endpoints privados.
- SEC-02: usuarios de tenant A y B con idéntico código U-1. A no puede leer, listar, modificar ni exportar datos de B; probar URL/ID alterado, Firestore SDK, Storage, endpoints con Admin SDK y búsquedas.
- SEC-03: capitán no puede elevar su rol ni reportar una asignación ajena sin autorización; viewer no escribe; roles suspendidos/revocados no acceden; testear acceso con sesión previamente iniciada.
- SEC-04: administrador SaaS gestiona tenants e invitaciones sin lectura rutinaria de datos personales. Un tenant no se puede autoasignar membresía a otro.
- SEC-05: no secretos ni datos reales en repo, logs o fixtures. Las descargas están autorizadas; teléfonos solo para roles y propósitos definidos.
- SEC-06: reglas Firestore y Storage probadas en emulador y staging; backend prueba todas las operaciones privilegiadas. No usar credenciales de producción en desarrollo.

## P0 — Ciclos y S-13
- CY-01: programar, cancelar o reportar no trabajado no abre ciclo ni altera fecha anterior de completado. No trabajado se guarda como resultado de salida independiente, no como sesión que requiere un ciclo inexistente.
- CY-02: A inicia el 02/05, B continúa el 16/05 y C completa el 26/06. S-13 muestra A, 02/05, 26/06; historia conserva B y C.
- CY-03: primer trabajo y completado el mismo día crea y cierra un ciclo único.
- CY-04: parcial no cambia lastCompletedAt. Cierre actualiza el ciclo y cache derivado de manera atómica; error intermedio no deja estado inconsistente.
- CY-05: dos reportes simultáneos no crean dos ciclos abiertos; reintentos no duplican sesiones (idempotencia, transacciones y validación).
- CY-06: cambio de nombre del capitán no modifica S-13 histórico. Corrección de capitán inicial solo para error acreditado, con permiso, motivo y auditoría; no se cambia al continuar.
- S13-01: 0, 2, 3, 4 y 5 ciclos en un período. Mostrar máximo 4 recientes, ordenados cronológicamente; conservar el historial restante. Sin fecha previa conocida dejar vacío y advertir, no inventar.
- S13-02: obtener último completado inmediatamente anterior a primer ciclo mostrado; cotejar con referencia Maquehue. Casos de corte y ciclos abiertos/solapados requieren decisión del propietario antes de habilitar exportación definitiva.
- S13-03: colores de campaña y leyenda en modo gestión; modo estándar sin modificación cromática. Mantener datos idénticos entre modalidades.
- S13-04: cotejar formulario y paginación con PDF de referencia; sin filas cortadas o texto ilegible; encabezados y fechas correctos. Probar 35 territorios en 2 páginas con 20 filas por página, si coincide con la referencia.
- S13-05: reconstrucción legado incierta se marca para revisión. Nunca generar como verificado un ciclo cuyo capitán inicial o fecha no se conoce.

## P0 — Programa
- PR-01: horarios editables por tenant, distintos números de salidas, diferentes tipos y modos. Cambiar jueves a grupos no requiere código; sábado con cuatro grupos en piloto.
- PR-02: excepción por fecha no modifica recurrencia; feriados y días sin predicación respetan reglas del tenant. Zoom puede carecer de casa/territorio.
- PR-03: disponibilidad de capitán y casa, fechas de ausencia, territorios bloqueados y colisiones; mostrar conflicto, impedir estados inválidos y permitir override autorizado cuando proceda.
- PR-04: publicar congela snapshots de datos del programa; editar posteriormente genera auditoría. Exportación PNG/PDF del formato clásico, sin interfaz de administración; revisar legibilidad y correspondencia con asignaciones.
- PR-05: programar varios territorios permite reportar resultado por territorio; grupo sin capitán asignado previamente registra capitán real autorizado al reportar; no inventar identidades.
- PR-06: territorio personal debe existir como modalidad/flujo explícito, no simularlo como predicación grupal; confirmar reglas de asignación, fechas y devolución con propietario.

## P1 — Territorios y catálogos
- TER-01: importar KML/KMZ con vista previa, correspondencia de códigos, validación de geometrías y duplicados; no sobrescribir sin confirmación.
- TER-02: mapa, tarjetas y lista coinciden en datos; selección y hover muestran información correcta. Estados y colores se derivan del trabajo real, asignaciones y campaña.
- TER-03: crear/editar/archivar capitanes y casas, disponibilidad recurrente y excepciones; preservar historia y relaciones; campos personales no aparecen a quien no corresponde.
- CAM-01: campaña inicial pendiente; parcial/completo se registra sin borrar historial normal; cerrar campaña conserva historial. Si campaña coincide con ciclo normal abierto, resolver política antes de automatizar.

## P0 — Migración y despliegue
- MIG-01: respaldo verificable y ensayo dry-run sin escritura; reporte de conteos, duplicados, errores y omitidos.
- MIG-02: cotejar muestra e historia, S-13 y programa con legado; comprobar que datos nuevos quedaron en tenant correcto; no migrar reglas abiertas antiguas.
- MIG-03: definir corte, reconciliar cambios desde respaldo y ensayar rollback; no perder reportes ingresados durante piloto.
- DEP-01: staging independiente, build de producción sin errores, verificación de acceso y smoke tests; aprobación expresa antes de cambiar URL o base de datos de producción.

## P1 — Diseño y usabilidad
- UX-01: identidad Geist, sidebar oscuro contraíble, fondo claro y teal, sin paneles/KPI redundantes.
- UX-02: 1366×768 y 1440×900. Programa utiliza 75% del área útil con detalle cerrado; los siete días son legibles y se puede asignar sin abrir configuración general.
- UX-03: nombres largos, más de dos horarios, cuatro grupos, estados vacíos y errores. Controles accesibles con teclado, foco visible, contraste suficiente.
- UX-04: ninguna acción ficticia; las opciones pendientes no aparecen como funcionales. Los documentos exportados conservan formato clásico.
 
## Registro de ejecución
Cada prueba debe registrar ID, fecha, ambiente, evidencia, resultado (PASS/FAIL/BLOCKED), versión/commit, responsable e incidencia. Este archivo contiene casos, no resultados ejecutados. Cualquier P0 FAIL/BLOCKED impide reemplazar el sistema legado. Los P1 pendientes impiden declarar el alcance completo y requieren aprobación explícita del propietario para un piloto limitado.
