<div align="center">
  <img src="assets/brand/Unwritten.gif" alt="Unwritten IV — All songs deserve lyrics." width="420" />

  <h1>Unwritten IV</h1>
  <p><strong><em>All songs deserve lyrics.</em></strong></p>

  <p>
    <a href="https://cho-se.github.io/unwritten/"><strong>Abrir Web App (Unwritten IV) ↗</strong></a>
    &nbsp;·&nbsp;
    <a href="https://cho-se.github.io/unwritten/versions/v2.1.1/">Archivo v2.1.1</a>
    &nbsp;·&nbsp;
    <a href="https://cho-se.github.io/unwritten/versions/v2.1.0/">Archivo v2.1.0</a>
    &nbsp;·&nbsp;
    <a href="https://cho-se.github.io/unwritten/versions/v2.0/">Archivo v2.0</a>
    &nbsp;·&nbsp;
    <a href="https://cho-se.github.io/unwritten/versions/v1.1.0/">Archivo v1.1.0</a>
    &nbsp;·&nbsp;
    <a href="https://cho-se.github.io/unwritten/versions/v1.0/">Archivo v1.0</a>
  </p>

  <p>
    <sub>Crafted with <strong>Antigravity</strong> · Identidad visual (No AI), dirección e idea original por <a href="https://github.com/cho-se"><strong>cho-se</strong></a></sub>
  </p>
</div>

---

## ¿Qué es Unwritten?

Los catálogos convencionales de letras cubren la música comercial, pero dejan en silencio miles de canciones independientes, demos caseros, lados B, grabaciones en vivo, música regional o pistas olvidadas que jamás tuvieron letra sincronizada en internet.

**Unwritten** *(anteriormente conocido como Unheard)* parte de una premisa simple —***All songs deserve lyrics.***—: es un estudio web ligero, gratuito y 100 % privado en el navegador que **escucha directamente el audio real de una pista** (desde un enlace de YouTube / YouTube Music o desde un archivo de audio local) usando la comprensión multimodal de **Google Gemini 3.5+** para transcribir y sincronizar cada verso y cada sílaba en formato `.lrc`.

---

## Novedades en `Unwritten IV` (`v4`)

- **Nueva identidad: `Unwritten IV`**:
  - El proyecto evoluciona de *Unheard* a **Unwritten** manteniendo su lema original *"All songs deserve lyrics."* y su estética **Neo-Brutalista monocromática**.
  - **Nuevo favicon estrella**: una estrella minimalista sucesora de la guitarra, exclusiva para el favicon del navegador (adaptativa a tema claro y oscuro).
  - **Cabecera tipográfica limpia**: dentro de la aplicación, el logotipo pasa a ser únicamente el título **Unwritten** separado por una línea horizontal de su lema *"All songs deserve lyrics."*, sin icono de guitarra.
  - **Salto a la versión IV (4)**: se omite deliberadamente el número 3 como parte de la hoja de ruta del proyecto.
  - **Animación de repositorio (`Unwritten.gif`)**: nueva identidad animada exclusiva para el repositorio de GitHub.
- **Migración transparente**: las configuraciones y claves guardadas en `localStorage` desde *Unheard* se migran automáticamente a `unwritten_*`.

---

## Historial de versiones anteriores (Unheard)

### `v2.1.1`
- **Corrección del error `HTTP 403` en llamadas a la API de Gemini**: reemplazo de `/v1beta/interactions` por `:generateContent` compatible con Gemini 3.5+ (filtrando bloques `thought` y con reintento automático si un modelo no acepta `thinkingConfig`).
- **Archivo completo en `versions/`**: preservación de [`versions/v2.1.0/`](versions/v2.1.0/index.html) y [`versions/v2.1.1/`](versions/v2.1.1/index.html).

### `v2.1.0`
- **Botón `Re-Sync AI`**: re-sincronización de tiempos palabra por palabra, sílabas extendidas y cierres de verso sobre letras editadas manualmente sin alterar el texto del usuario (con respaldo **Undo** / `Ctrl+Z`).
- **Estética Neo-Brutalista pura**: eliminación completa del fondo *Ambient Blur*.

### `v2.0`
- **Rediseño Neo-Brutalista Monocromático + Terminal Editorial** con tipografías locales (`Another Typewriter`, `JetBrains Mono`, `Plus Jakarta Sans`).
- **Motor acústico Word-Sync v2.0**: cadencia vocal real no uniforme, estiramiento silábico intra-palabra (melismas) y cierre obligatorio de verso (`<mm:ss.xx>`).
- **Soporte para Gemini 3.5+ y variantes** y autocompletado instantáneo de metadatos de YouTube.

---

## Características principales

- **Exportación instantánea en 3 formatos**: **Word-Sync** (Enhanced LRC palabra por palabra y sílaba por sílaba con cierre de verso), **Standard LRC** (verso por verso) y **Plain Text** (`.txt`).
- **Re-Sync AI no destructivo**: edita libremente cualquier palabra o verso y pulsa **Re-Sync AI** para que Gemini vuelva a repartir los tiempos acústicos sobre tu texto exacto sin reescribirlo.
- **YouTube + Local Audio**:
  - **YouTube / YouTube Music**: escucha el flujo directo y autocompleta título y artista.
  - **Local Audio** (`.mp3`, `.flac`, `.m4a`, `.wav`, `.ogg`, `.opus`): transcribe y sincroniza pistas locales que ni siquiera están subidas a internet.
- **Live Monitor & Lyric Studio**:
  - Reproductor sincronizado con resaltado en tiempo real (incluyendo sílabas intra-palabra e indicador de puentes instrumentales).
  - Edición fluida por versos, inspector desplegable de sílabas y marca `END` de cierre de verso, *Time Offset* global no destructivo (`-5s` a `+5s`), interruptor `Tags [ti/ar]` e historial **Undo** (`Ctrl+Z`).
- **100 % Client-Side**: tu API Key gratuita de [Google AI Studio](https://aistudio.google.com/app/apikey) se guarda exclusivamente en el `localStorage` de tu navegador, con modelo *Fallback* opcional ante límites `HTTP 429`.

---

## Estructura del proyecto

```text
.
├── index.html                  # Estudio principal Unwritten IV (GitHub Pages)
├── Iniciar Unwritten.sh        # Lanzador HTTP local (evita Error 153 de YouTube)
├── README.md                   # Documentación oficial del proyecto
├── assets/
│   ├── brand/                  # Identidad visual Unwritten IV
│   │   ├── favicon.svg         # Favicon estrella adaptativo
│   │   └── Unwritten.gif       # Animación exclusiva para GitHub
│   └── fonts/                  # Tipografías locales (Another Typewriter, JetBrains Mono, Plus Jakarta Sans)
└── versions/
    ├── v1.0/
    │   └── index.html          # Unheard v1.0 preservada
    ├── v1.1.0/
    │   └── index.html          # Unheard v1.1.0 preservada
    ├── v2.0/
    │   └── index.html          # Unheard v2.0 preservada
    ├── v2.1.0/
    │   └── index.html          # Unheard v2.1.0 preservada
    ├── v2.1.1/
    │   └── index.html          # Unheard v2.1.1 preservada
    └── v4/
        └── index.html          # Unwritten IV preservada
```

---

## Créditos

- **Identidad visual (No AI), idea original, curaduría tipográfica y dirección creativa**: [**cho-se**](https://github.com/cho-se).
- **Ingeniería de software, diseño de interfaz Neo-Brutalista y motor acústico**: Creado con **Antigravity** (Google DeepMind).
