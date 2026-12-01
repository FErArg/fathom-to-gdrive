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
  → crear y marcar las carpetas de equipo que falten → crear y marcar las de reunión que falten
  → subir los archivos que falten
```

Todo lo de Drive usa el nodo nativo **Google Drive** de n8n (buscar, crear carpeta, actualizar y crear archivo desde texto); no hay llamadas directas a la API de Google. Fathom no tiene nodo nativo, así que se usa el nodo HTTP Request con su API key.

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
   - la de Google Drive a los 6 nodos de Google Drive: *Drive: ya guardado*, *Crear/Marcar carpeta equipo*, *Crear/Marcar carpeta reunión* y *Subir archivo*.
5. **Carpeta de destino (nodo Config)**: la carpeta raíz se indica dentro del código del nodo **Config**, no en un campo de formulario.
   1. En Google Drive, abre la carpeta raíz y copia su ID, que es lo que aparece en la URL después de `/folders/`:
      ```
      https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz
                                             └────────── ID ───────────┘
      ```
   2. En n8n, haz doble clic en el nodo **Config**, el tercero empezando por la izquierda.
   3. En la primera línea del código, sustituye `ID_CARPETA_RAIZ` por ese ID y deja las comillas:
      ```js
      const ROOT_FOLDER_ID = '1AbCdEfGhIjKlMnOpQrStUvWxYz';
      ```
   4. Si hace falta, ajusta en las líneas siguientes `NO_TEAM` (nombre de la carpeta para reuniones sin equipo), `TIMEZONE` y `HOURS`. Guarda el workflow.

   La cuenta de Google de la credencial "Google Drive" de n8n tiene que poder escribir en esa carpeta: tiene que ser suya, estar compartida con ella con permiso de edición, o estar en una unidad compartida de la que es miembro.
6. **Migración inicial**: pulsa "Execute workflow".
7. **Activa** el workflow para que corra cada 6 h.

## A tener en cuenta

- **Alcance**: la API key solo ve las reuniones de quien la crea y las compartidas con esa persona o sus equipos. Las reuniones privadas de otros usuarios no son accesibles por API.
- **Equipo**: es el de quien graba la reunión. Una reunión compartida con varios equipos se guarda solo en la carpeta del equipo de quien la grabó.
- **Permisos**: una carpeta de equipo creada automáticamente hereda los permisos de la raíz. Si cada equipo debe ver solo lo suyo, comparte su carpeta con su Grupo de Google.
- **Renombrar un equipo en Fathom**: las reuniones nuevas van a una carpeta nueva con el nuevo nombre. La carpeta antigua se queda como está.
- **Rate limits**: en Fathom se hace como mucho 1 petición cada 12 s, para no superar el límite de peticiones pesadas incluso cuando baja a 5/min. En Drive, cada nodo reintenta 3 veces. Si en la migración inicial se pierde algún archivo por límite de Drive, relanza la migración: solo sube lo que falta.
- **Carpetas sin marca**: el nodo de Google Drive no permite poner marcas al crear una carpeta, así que se marcan justo después. Si ese segundo paso fallara, en la siguiente ejecución se crearía otra carpeta con el mismo nombre, y la primera se quedaría vacía (se puede borrar a mano).
- **Retención**: Fathom borra los vídeos a los 30 días. Lo guardado en Drive se conserva sin límite.
