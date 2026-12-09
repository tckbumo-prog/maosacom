# MAOSACOM

> Caso de estudio — aplicación web interna del área Comercial de **MAOSA** (Manuel Arroyo Ortega y Sucesores, S.A. de C.V.), Distribuidor Asociado de Pemex en Morelia, Michoacán, México.
> El código es privado y pertenece a la empresa; este repositorio documenta el problema, la arquitectura, las decisiones y los resultados.

🇺🇸 [Read in English](README.md)

**Mi puesto:** Desarrollo Web y Digitalización, área Comercial (en MAOSA desde junio de 2026). Diseñé y desarrollé la aplicación de principio a fin: prototipo en Lovable, migración a la plataforma de la empresa, modelo de datos y migraciones SQL, API, frontend, integraciones y publicaciones.  
**Periodo:** julio 2026 – hoy · **Estado:** en producción. La usan a diario las coordinadoras, auxiliares y ejecutivas del área comercial; Operaciones, a diario para generar vales; y Finanzas, cada semana para consultar el catálogo de clientes.

---

## El problema

El área Comercial hacía su trabajo diario a mano: los vales de retiro y las cartas responsivas se llenaban uno por uno desde plantillas, los folios se controlaban manualmente, los datos de clientes y estaciones estaban en archivos separados, las encuestas de satisfacción no tenían un lugar central y para saber cómo iban los pedidos de cada ejecutiva había que preguntar. No había historial de quién cambiaba qué y cada reporte se armaba a mano.

## La solución

Una aplicación web (que también se instala en el celular como PWA) que reúne el trabajo del área Comercial en un solo lugar, con permisos por nivel de usuario (coordinación, ejecutivo, vendedor, operaciones, finanzas, developer):

| Apartado | Qué hace |
|---|---|
| **Vales de retiro** | Lotes de hasta 500 vales con folios consecutivos por coordinación que nunca se repiten, usar un lote anterior como plantilla, vista previa e historial |
| **Cartas responsivas** | Asistente por pasos: una carta por transportista y terminal, INE de los firmantes, botón para duplicar e historial |
| **Catálogos y clientes** | Catálogo de clientes con asignación de ejecutiva, transportistas, unidades y operadores, comparación con el Portal de Estaciones de la empresa y alta de faltantes, exportación a Excel/CSV |
| **Encuestas a clientes** | Seguimiento de la encuesta (avance por coordinación, quién falta, ver respuesta por respuesta o resumido) y una página pública aparte para que contesten los clientes |
| **Programaciones** | Pedidos de cada ejecutiva, resumen, ranking, marca de «revisado» y notas; los campos de costo nunca se muestran |
| **Embarques** | Embarques del día por terminal y turno, con un refresco ligero que solo revisa la hora de la última copia |
| **Ventas y estaciones** | Ventas, clientes, por facturar y por cobrar de cada estación; ficha de la estación con vencimientos de documentos |
| **Asistente Osam** | Ayudante dentro de la app, con 9 estados de ánimo, que contesta con el manual y lleva a la pantalla correcta; el modo con IA (Gemini en Vertex AI) ya está hecho y probado, pero todavía no está encendido en producción |
| **Avisos por Telegram (n8n)** | La persona liga su Telegram con un código de un solo uso y recibe mensajes cuando los pide, a través de un flujo de n8n |
| **Reportes** | Documentos PDF y Word que se generan en el navegador (vales, cartas, reportes de encuesta) y exportaciones a Excel |
| **Capacitación y noticias** | Manuales de capacitación, noticias, campana de avisos, administración de usuarios y niveles, historial de cambios |

Los catálogos de transportistas, unidades y operadores se cargaron desde mi base de datos [**Transportistas**](https://github.com/tckbumo-prog/maosa-transportistas-db) (PostgreSQL) y se siguen alimentando de ella. Esa base tiene su propio caso de estudio.

## Arquitectura

```mermaid
flowchart LR
    P["Prototipo<br/>Lovable + Supabase<br/>(jul–oct 2026)"] -.->|migrado en oct 2026| W
    U["Navegador / PWA"] -->|cookie de sesión| S["Shell de la plataforma<br/>BFF / proxy<br/>login con Auth0"]
    S --> W["comercial-web<br/>SPA React en nginx"]
    S -->|"token + permisos"| A["comercial-api<br/>FastAPI en Cloud Run"]
    A --> DB[("Cloud SQL<br/>PostgreSQL<br/>seguridad por fila")]
    A -.->|"modo IA, aún apagado"| G["Gemini<br/>Vertex AI"]
    A -->|webhook de salida| N["n8n"] --> T["Telegram"]
    W --> R["PDF / Word / Excel<br/>generados en el navegador"]
    Q["Encuesta pública<br/>Cloud Run + Firestore"] -.->|puente de importación| DB
```

- **Micro-frontends tipo hub & spoke:** el Shell de la empresa se encarga del inicio de sesión y redirige a cada módulo. El módulo nunca ve el token de acceso y el backend es privado (solo se entra desde el Shell).
- **Seguridad en la base, renglón por renglón:** cada petición corre con un rol restringido de la base que lleva la identidad del usuario. Así, las 76 reglas de seguridad por fila que venían de Supabase deciden qué puede leer o escribir cada persona, aunque entre por la API. Los archivos siguen 15 reglas equivalentes.
- **Publicaciones:** al crear una etiqueta en Git, Cloud Build construye y publica en Cloud Run (primero el backend y luego el frontend). Los cambios a la base van en archivos SQL con número de versión, nunca a mano.

## Tecnologías

- **Backend:** Python, FastAPI, SQLAlchemy 2, psycopg 3, Pydantic, PostgreSQL, google-genai
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Router y Query, Radix UI, Recharts, react-hook-form + zod, pdf-lib, docx, PWA (manifest + service worker)
- **IA y automatización:** Gemini en Vertex AI con uso de herramientas (hecho, aún apagado), n8n, bot de Telegram
- **Nube:** Google Cloud Run, Cloud SQL, Cloud Build, Cloud Storage, Firestore, Auth0; prototipo en Lovable + Supabase
- **Prácticas:** migraciones SQL versionadas, seguridad por fila, pruebas de punta a punta contra PostgreSQL, historial de cambios, Git con etiquetas de publicación
- **Desarrollo asistido por IA:** Claude Code (Anthropic) para implementación, refactorización y revisión de código; cada cambio lo reviso y lo pruebo en local antes de publicarlo

## Decisiones clave

- **Prototipo en Lovable y después migrar.** Con Lovable + Supabase el área empezó a usar la app y a darle forma en pocas semanas. Cuando demostró que servía, se pasó a la plataforma de la empresa (inicio de sesión central, Cloud SQL, control) sin reescribir las pantallas: un sustituto del cliente de Supabase manda las mismas llamadas a unos cuantos endpoints genéricos y validados.
- **Los permisos se quedan junto a los datos.** En lugar de volver a programar los permisos en la API, se conservaron las mismas reglas de seguridad por fila y funciones de Supabase, y PostgreSQL las aplica en cada petición.
- **Cuidar el costo de la nube.** Consultas por rango de fechas y con límite de filas, nada que corra en segundo plano ni refrescos frecuentes, pocas conexiones a la base con tiempo máximo por consulta y registro de consultas lentas, y una revisión barata de la «última copia» antes de refrescar embarques. Además, el servicio en producción no puede escribir en la base por su cuenta.
- **Un asistente de IA que solo ve lo que ve el usuario.** Cada herramienta del asistente abre la base *como esa persona*, así que la seguridad por fila aplica a la IA igual que a las pantallas. Hay topes para las llamadas a herramientas, las filas que se mandan al modelo y el historial; las conversaciones no se guardan y los registros no llevan datos personales. Sin IA, Osam sigue contestando con el manual.
- **Integraciones solo de salida.** n8n recibe mensajes y nunca entra a la base; ligar Telegram usa códigos de un solo uso.
- **Encuesta pública aparte.** Los clientes contestan en una página separada con su propio almacenamiento; las respuestas entran a la app por un puente controlado.

## Retos resueltos

- Pasar una app de Supabase en uso a Cloud SQL y a la plataforma de la empresa, con datos y archivos, mientras la gente seguía trabajando.
- El proxy de la plataforma no deja pasar rutas de imágenes: las imágenes van dentro de la app y los íconos de la PWA se sirven sin extensión.
- Una alerta de lentitud porque una sola conexión a la base dejaba en fila las consultas lentas: se resolvió con pocas conexiones, tiempo máximo por consulta y registro de consultas lentas, sin pasarse del límite de conexiones de la base compartida.
- Unificar en una sola función de la base la regla de «qué pedido es de quién» (catálogo, Portal de Estaciones y quién lo programó), usada por todas las pantallas y por el asistente.
- Calidad de datos: transportistas duplicados unificados, clientes ligados al Portal de Estaciones con un identificador fijo y respuestas de encuesta sin estación conciliadas.
- Folios que nunca se repiten, aunque se use un lote como plantilla.

## Resultados

- El área Comercial, Operaciones y Finanzas trabajan en una sola app en lugar de plantillas y archivos separados.
- Los vales y las cartas salen del sistema con su folio e historial; ya nadie lleva los folios a mano.
- Más de 80 versiones publicadas (backend + frontend) y 38 archivos de migración SQL versionados; ningún cambio se aplicó fuera del control de versiones.
- 76 reglas de seguridad por fila comprobadas con 18 pruebas de punta a punta contra PostgreSQL.

---

*Construido sobre la plataforma compartida de micro-frontends de MAOSA (el Shell, la autenticación y las plantillas de CI/CD las mantiene el equipo de plataforma). El núcleo de IA del asistente se adaptó de otro módulo de la plataforma. Publicado con autorización de la empresa. No incluye código fuente, credenciales ni datos del negocio.*
