# Cagent-PGTD - Agentes de Investigación y Transcripción

Este repositorio contiene una colección de agentes para Cagent que facilitan la investigación web, descarga de audio de YouTube y transcripción automática.

## 📋 Requisitos

Antes de usar estos agentes, asegúrate de tener instalados los siguientes requisitos:

### Requisitos del Sistema
- **Python 3.8+**
- **Cagent** (framework de agentes)
- **openai-whisper** - Para transcripción de audio
- **yt-dlp** - Para descargar audio de YouTube

### Instalación de Dependencias

```bash
# Instalar yt-dlp
pip install yt-dlp

# Instalar openai-whisper
pip install openai-whisper

# También necesitarás ffmpeg para el procesamiento de audio
# En macOS:
brew install ffmpeg

# En Linux:
sudo apt install ffmpeg
```

## 🤖 Agentes Disponibles

### 1. Research Staff (`research_staff.yml`)

Agente coordinador que realiza búsquedas web, obtiene contenido de artículos y sintetiza la información.

**Capacidades:**
- Búsqueda web usando DuckDuckGo
- Descarga y extracción de contenido de artículos
- Síntesis automática de información (>500 palabras)
- Exportación a Markdown

**Sub-agentes:**
- `search_agent` - Busca artículos relevantes
- `fetch_agent` - Descarga contenido de URLs
- `synthesize_agent` - Genera resúmenes coherentes

**Uso:**
```bash
cagent run research_staff.yml "búsqueda sobre inteligencia artificial"
```

### 2. YouTube Downloader Agent (`youtube_downloader_agent.yml`)

Agente especializado en extraer audio de videos de YouTube en formato MP3.

**Capacidades:**
- Descarga audio de cualquier video de YouTube
- Conversión automática a formato MP3
- Gestión de rutas de salida personalizadas

**Uso:**
```bash
cagent run youtube_downloader_agent.yml
```

Ejemplo de prompt:
```
Descarga el audio de https://youtube.com/watch?v=VIDEO_ID y guárdalo en ./audio/video.mp3
```

### 3. YouTube Transcriber (`youtube_transcriber.yaml`)

Agente completo que combina descarga de audio y transcripción automática usando Whisper.

**Capacidades:**
- Descarga audio de YouTube
- Transcripción automática usando OpenAI Whisper
- Generación de archivos de texto con la transcripción
- Soporte para múltiples idiomas

**Uso:**
```bash
cagent run youtube_transcriber.yaml
```

Ejemplo de prompt:
```
Transcribe el video de YouTube: https://youtube.com/watch?v=VIDEO_ID
```

El agente:
1. Descargará el audio como MP3
2. Lo procesará con Whisper (modelo small)
3. Generará un archivo .txt con la transcripción

## 🔧 Configuración

### Modelos Disponibles

Los agentes utilizan los siguientes modelos de IA:

- **Gemini 2.5 Flash** (Google) - Para research_staff
- **GPT-OSS** (DMR) - Para agentes de YouTube

### Variables de Entorno

Asegúrate de configurar las claves API necesarias:

```bash
# Para Google Gemini
export GOOGLE_API_KEY="tu_clave_aquí"

# Para DMR (si aplica)
export DMR_API_KEY="tu_clave_aquí"
```

## 📝 Ejemplos de Uso

### Investigación y Síntesis
```bash
# Buscar artículos sobre un tema y generar un resumen
cagent run research_staff.yml "últimas tendencias en machine learning"
```

### Descargar Audio
```bash
# Solo descargar el audio
cagent run youtube_downloader_agent.yml
# Prompt: "Descarga el audio de [URL] como audio.mp3"
```

### Transcripción Completa
```bash
# Descargar y transcribir en un solo paso
cagent run youtube_transcriber.yaml
# Prompt: "Transcribe este video: [URL]"
```

## 🛠️ Personalización

### Modificar el Modelo de Whisper

Por defecto se usa el modelo `small`. Para cambiar a otro modelo, edita `youtube_transcriber.yaml`:

```yaml
cmd: "whisper $AUDIO_FILE_PATH --model medium --output_format txt --output_dir ."
```

Modelos disponibles: `tiny`, `base`, `small`, `medium`, `large`

### Formato de Salida de Whisper

Puedes cambiar el formato de salida modificando `--output_format`:
- `txt` - Texto plano
- `srt` - Subtítulos
- `vtt` - WebVTT
- `json` - JSON con timestamps

## 📁 Estructura del Proyecto

```
Cagent-PGTD/
├── README.md
├── research_staff.yml          # Agente de investigación web
├── youtube_downloader_agent.yml # Descargador de audio
└── youtube_transcriber.yaml    # Transcriptor completo
```

## 🐛 Resolución de Problemas

### Error: "yt-dlp no encontrado"
```bash
pip install --upgrade yt-dlp
```

### Error: "whisper no encontrado"
```bash
pip install --upgrade openai-whisper
```

### Error: "ffmpeg no encontrado"
```bash
# macOS
brew install ffmpeg

# Linux
sudo apt install ffmpeg
```

### Error de memoria con Whisper
Si tienes problemas de memoria, usa un modelo más pequeño:
```bash
whisper archivo.mp3 --model tiny
```

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo tu licencia preferida.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request si deseas mejorar estos agentes.
