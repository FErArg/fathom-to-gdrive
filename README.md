# Fathom → Google Drive (n8n 2.38)

Exporta cada reunión grabada en Fathom a Google Drive, organizada por equipo y por reunión. Solo lee de Fathom: nunca borra ni modifica nada allí.

```
Transcripciones Fathom/               ← carpeta raíz (ROOT_FOLDER_ID)
├── Sales/                            ← equipo de Fathom de quien grabó (recorded_by.team)
│   └── 2026-11-20 - Demo cliente/    ← fecha (Europe/Madrid) - título
│       ├── metadatos.md              ← ID, tipo, fechas, recorded_by, invitados, dominios, shared_with, idioma, enlaces
│       ├── transcripcion.md          ← transcripción con hora y hablante
│       ├── resumen.md                ← default_summary (Fathom lo genera en inglés)
│       ├── tareas.md                 ← action_items
│       ├── destacados.md             ← highlights
│       └── crm.md                    ← crm_matches
└── Sin equipo/
```

Solo se crea el archivo cuando Fathom tiene ese contenido. Si el resumen o las tareas llegan más tarde, se añaden en la siguiente ejecución.

## Cómo funciona

```
[Migración inicial (manual)] ─┐
[Cada 6 horas] ───────────────┴→ Config → Fathom GET /meetings (paginado, con todo incluido)
  → Drive: listar lo ya guardado
  → crear carpetas de equipo que falten → crear carpetas de reunión que falten
  → subir los archivos que falten
```

- **Comprobación contra Drive**: todo lo que crea el workflow lleva marcas ocultas de Drive (`properties`): `fathom_kind`, `fathom_team`, `fathom_recording_id` y `fathom_file`. En cada ejecución se lista lo que ya existe y solo se crea lo que falta. Si algo falla, la siguiente ejecución lo completa. La migración inicial se puede relanzar en cualquier momento sin crear duplicados.
- **Carpetas de equipo**: se crean solas con el nombre del equipo en Fathom. Si creas a mano bajo la raíz una carpeta con el nombre exacto de un equipo, el workflow la reutiliza. Así puedes crearla antes con los permisos correctos.
- **Renombrar o mover**: las carpetas y archivos se identifican por sus marcas, no por el nombre. Puedes renombrarlos o moverlos sin que se dupliquen. Si mandas algo a la papelera, se vuelve a crear.

## Instalación

1. **Fathom**: genera la API key en Settings → API Access. Usa un usuario con acceso a todos los equipos (ver "Alcance").
2. **n8n, credenciales** (quedan cifradas con `N8N_ENCRYPTION_KEY`):
   - *Header Auth* llamada `Fathom API key`, con Name `X-Api-Key` y la key como valor.
   - *Google Drive OAuth2* llamada `Google Drive`.
3. **Drive**: crea la carpeta raíz, por ejemplo en una unidad compartida. Opcionalmente, crea dentro las carpetas de cada equipo y compártelas con su Grupo de Google.
4. **Importa** `fathom-transcripts.n8n.json` y asigna las credenciales:
   - la de Fathom al nodo *Fathom: listar reuniones*;
   - la de Google Drive a los nodos *Drive: ya guardado*, *Crear carpeta equipo*, *Crear carpeta reunión* y *Subir archivo*.
5. **Nodo Config**: pon el ID de la carpeta raíz en `ROOT_FOLDER_ID` (es lo que aparece en la URL después de `/folders/`). Si hace falta, ajusta `TIMEZONE` y `HOURS`.
6. **Migración inicial**: pulsa "Execute workflow".
7. **Activa** el workflow para que corra cada 6 h.

## A tener en cuenta

- **Alcance**: la API key solo ve las reuniones de quien la crea y las compartidas con esa persona o sus equipos. Las reuniones privadas de otros usuarios no son accesibles por API.
- **Equipo**: es el de quien graba la reunión. Una reunión compartida con varios equipos se guarda solo en la carpeta del equipo de quien la grabó.
- **Permisos**: una carpeta de equipo creada automáticamente hereda los permisos de la raíz. Si cada equipo debe ver solo lo suyo, comparte su carpeta con su Grupo de Google.
- **Renombrar un equipo en Fathom**: las reuniones nuevas van a una carpeta nueva con el nuevo nombre. La carpeta antigua se queda como está.
- **Rate limits**: en Fathom se hace como mucho 1 petición cada 12 s, para no superar el límite de peticiones pesadas incluso cuando baja a 5/min. Drive: 1 escritura cada 300 ms. La migración inicial tarda, pero no satura nada.
- **Retención**: Fathom borra los vídeos a los 30 días. Lo guardado en Drive se conserva sin límite.
