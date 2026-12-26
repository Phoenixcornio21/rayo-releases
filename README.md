# ⚡ Rayo — Instaladores Oficiales (Windows x64 + Android arm64)

**Rayo v1.0.5** es un acelerador de descargas de alto rendimiento para **Windows x64** y **Android (`arm64-v8a`)** desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge**, los **paquetes firmados para Android** (`.apk` directo y `.aab` para Google Play Store), la **[Política de Privacidad](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Novedades v1.0.5 (Windows x64 + Android + Extensión)

- **100 % compatible con TikTok, redes sociales y reproductores nativos (adiós a *"No se pudo decodificar"*)**:
  - **Sanitización automática de nombres de vídeo**: elimina emojis, `#`, `¿`, `?`, `·`, `/`, `\`, `:`, `*`, `"`, `<`, `>`, `|` y espacios múltiples; limita el nombre base a **50 caracteres `[A-Za-z0-9_]`** y fuerza siempre `.mp4` (colisiones como `_1.mp4`).
  - **Priorización de H.264 (`avc1`) + AAC (`mp4a`)** en todos los extractores (`yt-dlp`, Facebook, Instagram, `<video>` y extensión), descartando `av01`/`vp09` siempre que exista alternativa H.264.
  - **Conversión/unión automática post-descarga**:
    - **Android**: inspecciona códecs con `MediaExtractor` y transcodifica/une en segundo plano a **H.264 + AAC `.mp4`** con **`Media3 Transformer` (`MediaCodec`)** y respaldo automático a `libffmpeg.so` embebido (`libx264` + `aac` + `+faststart`).
    - **Windows x64**: **`ffmpeg.exe` (`libx264`) ahora viene empaquetado dentro del instalador `.exe`/`.msi`** y, si un vídeo no es `h264`, lo recodifica silenciosamente (`CREATE_NO_WINDOW`) a `libx264`/`yuv420p` + `aac 128k` + `+faststart`.
- **Incluye todas las mejoras de v1.0.4 y v1.0.3**: navegador e historial persistentes cifrados, notificaciones con acciones **Abrir archivo** / **Ver en Rayo**, extracción automática multi-paso Facebook/portales, píldora flotante `⚡ Rayo` y alineación nativa **16 KB**.

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

### Android (`arm64-v8a`, Android 8.0+)
1. **Edición directa (completa):** descarga **`Rayo_1.0.5_Android_arm64.apk`** en tu teléfono, ábrelo desde Descargas y permite instalar apps desde esa fuente cuando Android lo solicite.
2. **Paquete Google Play Console:** **`Rayo_1.0.5_PlayStore.aab`** (sin `REQUEST_INSTALL_PACKAGES` ni descarga de YouTube).

### Windows x64 (`ffmpeg.exe` incluido)
1. **`Rayo_1.0.5_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.5_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge v1.0.5):
   - Descomprime el ZIP en una carpeta fija.
   - Abre `chrome://extensions` o `edge://extensions`, activa **Modo de desarrollador** y pulsa **Cargar descomprimida** seleccionando esa carpeta (o recárgala si ya estaba instalada).

### Sumas criptográficas y privacidad
- **`SHA256SUMS.txt`** (sumas de verificación oficiales de los 5 paquetes).
- **Política de Privacidad:** [PRIVACY_POLICY.md](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)
- **Huella SHA-256 del certificado oficial de firma Android (RSA-4096 v2/v3):**
  `5751e7b802d1a6f88837ea7c988acb5697d756f24f9af64b8a8a805eb3b2aff8`

## Verificación de integridad (SHA-256)

En **Windows (PowerShell)**:

```powershell
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.5_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.5_Android_arm64.apk
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.5_PlayStore.aab
Get-Content .\SHA256SUMS.txt
```

En **Linux / macOS / Termux**:

```bash
sha256sum -c SHA256SUMS.txt
```

## Créditos y derechos de autor

- **Desarrollado por:** Michael Valencia Ferreyra
- **Empresa / Marca:** Satélite Pro · SATELITE TRANSFER S.A.C.
- **Copyright © 2026 Michael Valencia Ferreyra · SATELITE TRANSFER S.A.C. Todos los derechos reservados.**
