# Fathom → transcripciones .md en Google Drive (n8n 2.38)

```
[Migración inicial (manual)] ─┐
[Cada 6 horas] ───────────────┴→ Config → Fathom GET /meetings (paginado, con transcript)
  → 1 item por reunión → Drive: listar lo ya guardado → Generar .md solo de lo que falta
  → Google Drive: subir a la carpeta del equipo
```

- **Migración inicial**: se lanza a mano una vez desde el botón "Execute workflow". Trae todo el histórico de Fathom.
- **Modo periódico**: cada 6 h revisa las reuniones de las últimas 24 h. Primero comprueba contra Drive cuáles ya están subidas y solo sube las que faltan. Si una subida falla, se reintenta sola en las siguientes 3 ejecuciones. La fuente de verdad es Drive, no el historial de n8n.
- **Organización**: una carpeta por equipo de Fathom (`recorded_by.team`). Las reuniones sin equipo, o de equipos no mapeados, van a la carpeta "Sin equipo". Los nombres de archivo son `AAAA-MM-DD_Titulo_<recordingId>.md`, así que salen ordenados por fecha y el ID evita duplicados.

## Instalación

1. **Fathom**: genera la API key en Settings → API Access. Usa un usuario con visibilidad sobre todos los equipos (ver "Alcance").
2. **n8n, credenciales**:
   - *Header Auth* llamada `Fathom API key`, con Name `X-Api-Key` y la key como valor.
   - *Google Drive OAuth2* llamada `Google Drive`.
   Las credenciales quedan cifradas con `N8N_ENCRYPTION_KEY`.
3. **Google Drive**: crea una carpeta por equipo más "Sin equipo". Lo recomendable es una unidad compartida, con cada carpeta compartida con el Grupo de Google del equipo.
4. **Importa** `fathom-transcripts.n8n.json`, asigna las credenciales a los 3 nodos que las usan y edita el nodo **Config**:
   - `FOLDERS`: nombre exacto del equipo en Fathom → ID de la carpeta. El ID es lo que aparece en la URL de la carpeta después de `/folders/`.
   - `FALLBACK`: ID de la carpeta "Sin equipo".
5. **Migración inicial**: pulsa "Execute workflow". Luego revisa la carpeta "Sin equipo": si hay equipos sin mapear, añádelos a `FOLDERS` y mueve sus archivos a mano.
6. **Activa** el workflow para que corra cada 6 h.

## A tener en cuenta

- **Alcance**: la API key solo ve las reuniones del usuario que la crea y las compartidas con él o con sus equipos. Las reuniones privadas de otros usuarios no son accesibles por API con ninguna key. Para tenerlo "todo", el admin de Fathom tiene que configurar que las grabaciones se compartan con los equipos, y la key tiene que ser de un usuario con acceso a todos ellos.
- **Rate limit**: Fathom permite 30 peticiones "pesadas" por minuto, que pueden bajar a 5. El nodo espera 12 s entre páginas, así que la migración inicial tarda, pero no satura el límite.
- **Cambiar de equipo**: la carpeta se decide por el equipo de quien grabó la reunión. Si mueves un archivo a otra carpeta mapeada, no se duplica, porque la comprobación busca en todas las carpetas configuradas.
- **Retención**: Fathom borra los vídeos a los 30 días. Las transcripciones en Drive se conservan sin límite.
