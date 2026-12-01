# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [SemVer](https://semver.org/lang/es/).

## 0.1.0 (837b643)

### Añadido
- Workflow n8n `fathom-transcripts.n8n.json`: exporta las transcripciones de Fathom a `.md` en Google Drive.
  - Migración inicial manual de todo el histórico y ejecución automática cada 6 h con ventana de 24 h.
  - Comprobación contra Drive antes de subir: solo sube lo que falta y reintenta lo fallido.
  - Una carpeta por equipo de Fathom, con carpeta "Sin equipo" para lo no mapeado.
- `README.md` con instalación, alcance de la API key, rate limits y retención.
- `.gitignore` para secretos, transcripciones exportadas y ficheros de sistema.
