# D-TERRITORIO 4.0 — Arranque de implementación
Fecha: 08-12-2026. Ejecutar en Codex desde el Mac del propietario. Este documento autoriza únicamente el trabajo de desarrollo solicitado; no autoriza alterar producción.

## 1. Preparación real
- Comprobar Git, Node LTS compatible con Next.js, gestor de paquetes y sesión GitHub CLI (si existe). No solicitar contraseñas ni tokens por chat. Si falta autorización, indicar el paso concreto y continuar localmente.
- Crear carpeta local nueva d-territorio-v4; no usar ni alterar el checkout del legado.
- Obtener únicamente docs/v4 de la rama v4-planning de https://github.com/heise94/d-territorio-firebase-studio. Copiarlos a docs/ en el nuevo proyecto. No copiar código, datos personales, reglas inseguras o credenciales del legado. Confirmar que la carpeta nueva contiene los documentos y que no se ha cambiado el repositorio anterior.
- Crear repositorio PRIVADO heise94/d-territorio-v4 si no existe, previa comprobación de permisos y propietario. Si existe, inspeccionar antes de modificar. Si no hay capacidad, entregar instrucciones para crearlo; no usar repo público como alternativa.
- Crear AGENTS.md en raíz con reglas de trabajo y referencias a docs. Aplicar UI-DESIGN-SYSTEM sección 22 y SCREEN-SPECS sección 28 como decisiones visuales vigentes. Resolver contradicciones funcionales con el propietario; no inventar reglas.
- Inicializar Next.js App Router, TypeScript estricto, Tailwind, Geist, Lucide, componentes reutilizables, ESLint y pruebas. Usar versiones compatibles y fijar lockfile. No Flutter. No añadir dependencias sin justificación.

## 2. Primera entrega ejecutable
- Layout Spatial OS: sidebar oscuro contraíble, topbar clara y tenant activo, fondo #F4F7F8, superficies blancas, texto #12212A, acentos teal #12D6A0 con contraste suficiente. Sin D-Assist, clima ni adornos que quiten espacio. Desktop primero.
- Navegación a Inicio, Territorios, Programa, Capitanes, Casas, Campañas, S-13, Ajustes. Solo mostrar funcionalidades implementadas como operativas. Pantallas pendientes identificadas como tales, sin datos ficticios presentados como reales.
- Construir primero shell y ruta de Programa con calendario de siete días, amplio, sin panel permanente. Tarjetas legibles y panel de edición bajo demanda. No fijar horarios ni grupos en código; en desarrollo usar fixture sintético explícito. Si se muestra información demostrativa, identificarla y evitar datos reales.
- Configurar Firebase Auth, Firestore y Storage en entorno independiente de desarrollo. Emuladores si proyecto nuevo aún no existe. Definir variables públicas de configuración y secretos solo en entorno; .env.example sin valores privados. No conectar al Firebase legado.
- Implementar membresías con UID como clave o lookup determinista, autorización servidor y reglas deny-by-default. Separar admin plataforma de admin congregación. No asumir que un rol permite acceso a cualquier tenant. Firestore/Storage y endpoints privados deben probar aislamiento con dos tenants sintéticos. No publicar hasta validar.
- Aplicar snapshots y operaciones transaccionales al futuro motor de ciclos; no desarrollar reglas S-13 ambiguas sin resolver. No trabajar S-13 antes de que ciclo/sesión sean consistentes.

## 3. Criterio de término del primer bloque
- App ejecuta localmente y build, typecheck, lint y pruebas pasan (registrar comandos y resultados reales).
- Mostrar captura de pantalla de la app real a 1366x768 o 1440x900; comparar con mockup aprobado de Territorios si el propietario lo aporta. No confundir imagen conceptual con código.
- Autenticación y aislamiento comprobados con emulador o desarrollo; si faltan credenciales/proyecto, indicar explícitamente qué quedó bloqueado.
- README con pasos reproducibles de instalación, ejecución y pruebas; commit inicial y push únicamente al repo privado nuevo si existe y está autorizado.
- Reporte conciso: ruta local, repo/commit, funciones realmente operativas, pruebas y pendientes. No marcar tareas como hechas si no se verificaron.
- Luego continuar catálogo/mapa, capitanes/casas, programa, sesiones/ciclos/S-13, campañas y ensayo de migración, según RELEASE-2026-12-14.md y ACCEPTANCE-TESTS.md. Nunca cortar producción ni migrar datos reales sin aprobación explícita.
