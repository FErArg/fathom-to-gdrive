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

## Dos workflows

| Archivo | Cuándo se usa | Arranque |
|---|---|---|
| `fathom-1-importacion-inicial.n8n.json` | **Una vez**, para traer todo el histórico | Manual ("Execute workflow"), relanzar hasta que no quede nada |
| `fathom-2-cada-6-horas.n8n.json` | **Siempre**, después de la importación | Automático cada 6 h (revisa las últimas 24 h) |

Los dos tienen los mismos pasos y solo cambian los ajustes del nodo **Config**:

```
Config → Fathom: listar reuniones (ligero, sin transcripción) → Drive: ya guardado → Pendientes
  → bucle "Reunión a reunión":
       Pausa → Drive: estado de la reunión → Fathom: transcripción → Fathom: resumen → Preparar
       → crear y marcar la carpeta de equipo si falta → crear y marcar la carpeta de reunión si falta
       → subir los .md que falten → siguiente reunión
  → Resumen (cuántas se procesaron y cuántas quedan)
```

- **Reunión a reunión**: el listado de Fathom es ligero (incluye tareas, destacados y CRM, pero no la transcripción ni el resumen). La transcripción y el resumen se piden de una reunión en una, con una pausa antes de cada una, y su carpeta y archivos se crean antes de pasar a la siguiente. En Drive las reuniones aparecen completas una a una.
- **Solo lo pendiente**: antes del bucle se mira en Drive qué hay ya guardado. Las reuniones completas se saltan sin pedir nada a Fathom.
- **Tope por ejecución** (solo en la importación inicial): procesa como mucho `MAX_PER_RUN` reuniones (100 por defecto) para no saturar la memoria de n8n. El nodo **Resumen** muestra `quedan`; relanza el workflow hasta que sea 0.
- **Comprobación contra Drive**: todo lo que se crea lleva marcas ocultas de Drive (`properties`): `fathom_kind`, `fathom_team`, `fathom_recording_id` y `fathom_file`. Solo se crea lo que falta, y relanzar cualquiera de los dos workflows no duplica nada.
- **Carpetas de equipo**: se crean solas con el nombre del equipo en Fathom. Si creas a mano bajo la raíz una carpeta con el nombre exacto de un equipo, se reutiliza. Así puedes crearla antes con los permisos correctos.
- **Renombrar o mover**: las carpetas y archivos se identifican por sus marcas, no por el nombre. Puedes renombrarlos o moverlos sin que se dupliquen. Si mandas algo a la papelera, se vuelve a crear.
- **Nodos**: todo lo de Drive usa el nodo nativo **Google Drive** de n8n. Fathom no tiene nodo nativo, así que se usa HTTP Request con su API key.

## Instalación

1. **Fathom**: en Settings → API Access elige **Generate API Key** (no "Create Public App") con un usuario que tenga acceso a todos los equipos. El *Webhook secret* no se usa.
2. **n8n, credenciales** (quedan cifradas con `N8N_ENCRYPTION_KEY`):
   - *Header Auth* llamada `Fathom API key`, con Name `X-Api-Key` y la key como valor.
   - *Google Drive OAuth2* llamada `Google Drive`.
3. **Drive**: crea la carpeta raíz, por ejemplo en una unidad compartida. Opcionalmente, crea dentro las carpetas de cada equipo y compártelas con su Grupo de Google. La cuenta de Google de la credencial tiene que poder escribir en ella: tiene que ser suya, estar compartida con permiso de edición, o estar en una unidad compartida de la que es miembro.
4. **Importa los dos workflows** y, en cada uno, asigna las credenciales:
   - la de Fathom a los 3 nodos *Fathom: …* (listar reuniones, transcripción, resumen);
   - la de Google Drive a los 7 nodos de Google Drive: *Drive: ya guardado*, *Drive: estado de la reunión*, *Crear/Marcar carpeta equipo*, *Crear/Marcar carpeta reunión* y *Subir archivo*.
5. **Carpeta de destino (nodo Config, en los dos workflows)**: la carpeta raíz se indica dentro del código del nodo **Config**, no en un campo de formulario.
   1. En Google Drive, abre la carpeta raíz y copia su ID, que es lo que aparece en la URL después de `/folders/`:
      ```
      https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz
                                             └────────── ID ───────────┘
      ```
   2. En n8n, haz doble clic en el nodo **Config**, el segundo empezando por la izquierda.
   3. En la primera línea del código, sustituye `ID_CARPETA_RAIZ` por ese ID y deja las comillas:
      ```js
      const ROOT_FOLDER_ID = '1AbCdEfGhIjKlMnOpQrStUvWxYz';
      ```
   4. Si hace falta, ajusta las líneas siguientes y guarda el workflow:
      - `NO_TEAM`: nombre de la carpeta para reuniones sin equipo;
      - `TIMEZONE`;
      - `WAIT_SECONDS`: pausa antes de cada reunión;
      - `MAX_PER_RUN`: reuniones por ejecución;
      - `HOURS`: solo en el de cada 6 h.

   Pon el mismo `ROOT_FOLDER_ID` en los dos workflows.
6. **Importación inicial**: abre *1. Importación inicial* y pulsa "Execute workflow". Al terminar, mira la salida del nodo **Resumen**. Si `quedan` es mayor que 0, vuelve a ejecutarlo hasta que sea 0.
7. **Ejecución cíclica**: activa *2. Cada 6 horas*. Puedes activarlo antes de terminar la importación, porque los dos se coordinan a través de las marcas en Drive. Solo conviene que no se ejecuten a la vez.

## A tener en cuenta

- **Alcance**: la API key solo ve las reuniones de quien la crea y las compartidas con esa persona o sus equipos. Las reuniones privadas de otros usuarios no son accesibles por API.
- **Equipo**: es el de quien graba la reunión. Una reunión compartida con varios equipos se guarda solo en la carpeta del equipo de quien la grabó.
- **Permisos**: una carpeta de equipo creada automáticamente hereda los permisos de la raíz. Si cada equipo debe ver solo lo suyo, comparte su carpeta con su Grupo de Google.
- **Renombrar un equipo en Fathom**: las reuniones nuevas van a una carpeta nueva con el nuevo nombre. La carpeta antigua se queda como está.
- **Rate limits**: cada reunión hace 2 peticiones "pesadas" a Fathom (transcripción y resumen). Fathom permite 30 por minuto, que pueden bajar a 5. Con `WAIT_SECONDS = 24` la importación inicial aguanta incluso ese límite más bajo, a unas 2,5 reuniones por minuto (1.000 reuniones ≈ 7 h en ejecuciones de 100). Si Fathom no baja su límite, puedes reducir la pausa a 5 s. En Drive, cada nodo reintenta 3 veces. Lo que falle se completa en la siguiente ejecución.
- **Reuniones sin transcripción o sin resumen**:
  - En la importación inicial, la reunión se guarda con lo que tenga (como mínimo `metadatos.md`). `metadatos.md` guarda en una marca oculta (`fathom_docs`) la lista de documentos de la reunión, así que la reunión cuenta como completa y no ocupa el tope `MAX_PER_RUN` en los relanzamientos.
  - Si Fathom da un error que no sea 404, no se sube nada de esa reunión y se reintenta en el siguiente relanzamiento.
  - En el workflow de cada 6 h, la reunión se vuelve a revisar en cada ejecución mientras esté en la ventana de 24 h (2 peticiones a Fathom), pero no se duplica nada.
- **Carpetas sin marca**: el nodo de Google Drive no permite poner marcas al crear una carpeta, así que se marcan justo después. Si ese segundo paso fallara, en la siguiente ejecución se crearía otra carpeta con el mismo nombre, y la primera se quedaría vacía (se puede borrar a mano).
- **Retención**: Fathom borra los vídeos a los 30 días. Lo guardado en Drive se conserva sin límite.
