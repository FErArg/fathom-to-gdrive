# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [SemVer](https://semver.org/lang/es/).

## 0.3.1 (40158a6)

### Corregido
- Importación inicial: dejaba de avanzar hacia las reuniones antiguas. Las reuniones sin transcripción o sin resumen en Fathom no guardaban nada y seguían pendientes, así que en cada relanzamiento ocupaban de nuevo el tope `MAX_PER_RUN` (Fathom las da de la más nueva a la más antigua) y las anteriores nunca se procesaban.
  - Ahora esas reuniones se guardan con lo que tengan (como mínimo `metadatos.md`), y `metadatos.md` lleva la marca `fathom_docs` con la lista de documentos de la reunión. Con ella la reunión cuenta como completa.
  - Si Fathom devuelve un error distinto de 404, no se sube nada de esa reunión y se reintenta en el siguiente relanzamiento.
- El workflow de cada 6 h no cambia.

### Cambiado
- `GUIA-USUARIOS.md`: explica los dos procesos (importación inicial y copia cada 6 h) y añade la pregunta sobre las reuniones antiguas.
- `README.md`: nota sobre reuniones sin transcripción o sin resumen en cada workflow.

## 0.3.0 (a5831d5)

### Añadido
- `fathom-1-importacion-inicial.n8n.json`: workflow manual para traer todo el histórico, reunión a reunión, con pausa configurable (`WAIT_SECONDS = 24`) y tope por ejecución (`MAX_PER_RUN = 100`). Se relanza hasta que el nodo **Resumen** indique `quedan: 0`.
- `fathom-2-cada-6-horas.n8n.json`: workflow automático cada 6 h que revisa las últimas 24 h con el mismo proceso.
- Nodo **Resumen** con las reuniones procesadas y las que quedan.

### Cambiado
- El listado de Fathom es ligero: incluye tareas, destacados y CRM, pero no la transcripción ni el resumen, que se piden por reunión (`/recordings/{id}/transcript` y `/summary`).
- Cada reunión se procesa completa (carpetas y archivos) antes de pasar a la siguiente; las reuniones ya completas en Drive se saltan sin llamar a Fathom.
- La búsqueda en Drive es por reunión, así que una carpeta de equipo nueva no se duplica aunque varias reuniones seguidas sean de ese equipo.
- README: instalación de los dos workflows, credenciales por nodo y ajustes del nodo Config.

### Eliminado
- `fathom-transcripts.n8n.json`, sustituido por los dos workflows anteriores.

## 0.2.2 (645061a)

### Añadido
- `GUIA-USUARIOS.md`: explicación sencilla para usuarios no técnicos (qué hace, dónde encontrar las reuniones, qué contiene cada documento y preguntas frecuentes).

### Cambiado
- `README.md`: instrucciones paso a paso para indicar la carpeta raíz de Drive (`ROOT_FOLDER_ID` en el nodo Config) y los permisos que necesita la cuenta de Google.
- `.gitignore`: excepción para `GUIA-USUARIOS.md`.

## 0.2.1 (7a74e56)

### Cambiado
- Todas las operaciones en Drive usan el nodo nativo **Google Drive** de n8n en lugar de llamadas HTTP a la API de Google: buscar lo guardado (*Advanced Search*), crear carpeta, marcarla con *update* (el nodo no admite properties al crear carpetas) y crear archivos desde texto con sus properties.
- La credencial de Google Drive se asigna ahora a 6 nodos (ver README).

### Notas
- Sin cambios en la estructura de carpetas, los documentos generados ni la comprobación contra Drive.
- Si falla el marcado de una carpeta recién creada, la siguiente ejecución crea otra con el mismo nombre y la primera queda vacía.

## 0.2.0 (17a2e2d)

### Añadido
- Estructura en Drive `raíz / <equipo de Fathom> / "AAAA-MM-DD - Título" /`; las carpetas de equipo se crean solas y se reutilizan las creadas a mano bajo la raíz.
- Un documento por tipo de contenido en cada reunión: `metadatos.md`, `transcripcion.md`, `resumen.md`, `tareas.md`, `destacados.md` y `crm.md`. Solo se crean si Fathom tiene ese contenido.
- `metadatos.md` con recording_id, meeting_type, fechas (created, scheduled, recording), recorded_by, calendar_invitees, calendar_invitees_domains_type, shared_with, transcript_language y enlaces.
- La petición a Fathom pide también resumen, tareas, momentos destacados y coincidencias CRM.

### Cambiado
- La comprobación contra Drive usa marcas ocultas (`properties`) en carpetas y archivos, no el nombre: se pueden renombrar o mover sin duplicar, lo que falte se completa en la siguiente ejecución y la migración inicial se puede relanzar.
- Las operaciones en Drive se hacen con la API de Drive directamente (crear carpetas y subir archivos multipart), con 1 escritura cada 300 ms.
- La configuración solo pide `ROOT_FOLDER_ID`, `TIMEZONE` y `HOURS`; desaparece la tabla equipo → carpeta.
- Fechas de carpeta y horas en zona `Europe/Madrid`.

## 0.1.0 (837b643)

### Añadido
- Workflow n8n `fathom-transcripts.n8n.json`: exporta las transcripciones de Fathom a `.md` en Google Drive.
  - Migración inicial manual de todo el histórico y ejecución automática cada 6 h con ventana de 24 h.
  - Comprobación contra Drive antes de subir: solo sube lo que falta y reintenta lo fallido.
  - Una carpeta por equipo de Fathom, con carpeta "Sin equipo" para lo no mapeado.
- `README.md` con instalación, alcance de la API key, rate limits y retención.
- `.gitignore` para secretos, transcripciones exportadas y ficheros de sistema.
