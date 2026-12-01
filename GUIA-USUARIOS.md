# Cómo funciona el archivo automático de reuniones de Fathom

## ¿Qué hace?

Guarda automáticamente en Google Drive una copia por escrito de cada reunión grabada con Fathom: lo que se dijo, el resumen, las tareas y los datos de la reunión.

## ¿Por qué?

Fathom borra los vídeos a los 30 días. Con este sistema no perdemos el contenido de las reuniones: el texto se guarda en Drive y se conserva siempre.

## ¿Cómo funciona?

Hay dos procesos:

**1. Importación inicial (una sola vez)**
Al poner el sistema en marcha, se copian a Drive todas las reuniones que ya había en Fathom. Va reunión a reunión, con una pequeña pausa entre una y otra para no saturar Fathom, así que puede tardar varias horas. Durante ese tiempo verás aparecer las carpetas poco a poco, cada una ya completa. La persona que administra el sistema la lanza las veces que haga falta hasta que no queda ninguna reunión pendiente.

**2. Copia automática (cada 6 horas, siempre)**
1. Cada 6 horas, el sistema le pregunta a Fathom si hay reuniones nuevas.
2. Si las hay, descarga su contenido por escrito.
3. Lo guarda en Drive, en la carpeta del equipo que grabó la reunión.

Los dos procesos comprueban antes qué hay ya en Drive, así que nunca duplican nada. Si algo falla, se vuelve a intentar en la siguiente vuelta.

Nadie tiene que hacer nada: después de la importación inicial, funciona solo.

## ¿Dónde encuentro mis reuniones?

En Google Drive, dentro de la carpeta **Transcripciones Fathom**:

```
Transcripciones Fathom
├── Ventas
│   └── 2026-11-20 - Demo cliente
├── Marketing
└── Sin equipo
```

Cada reunión tiene su propia carpeta, con la fecha y el nombre de la reunión, y dentro encontrarás hasta seis documentos:

| Documento | Qué contiene |
|---|---|
| **metadatos** | Cuándo fue, cuánto duró, quién la grabó y quién estaba invitado |
| **transcripcion** | Todo lo que se dijo, con quién lo dijo y en qué minuto |
| **resumen** | El resumen que hace Fathom (en inglés) |
| **tareas** | Las tareas que salieron de la reunión y quién se encarga |
| **destacados** | Los momentos que se marcaron como importantes |
| **crm** | Los clientes y oportunidades relacionados |

Si una reunión no tiene alguno de estos contenidos, ese documento no aparece.

## Preguntas frecuentes

**¿Se borra algo en Fathom?**
No. El sistema solo lee de Fathom, nunca borra ni cambia nada. Los vídeos se borran a los 30 días por la configuración que ya tiene Fathom.

**¿Cuánto tarda en aparecer una reunión?**
Como mucho unas 6 horas después de que Fathom termine de procesarla.

**¿Están también las reuniones antiguas?**
Sí, las copia la importación inicial. Mientras esté en marcha, puede que algunas antiguas todavía no aparezcan.

**¿Están todas las reuniones?**
Están las que se comparten con el equipo en Fathom. Las que alguien deja como privadas no se copian.

**¿Quién puede verlas?**
Las personas con acceso a la carpeta de su equipo en Drive.

**¿Puedo mover o renombrar una carpeta?**
Sí. El sistema la sigue reconociendo y no la duplica. Pero no la mandes a la papelera, porque entonces la vuelve a crear.
