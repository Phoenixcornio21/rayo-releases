# ⚡ Rayo — Instaladores Oficiales (Windows x64 + Android arm64)

**Rayo v1.0.9** es un acelerador de descargas de alto rendimiento para **Windows x64** y **Android (`arm64-v8a`)** desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge**, los **paquetes firmados para Android** (`.apk` directo y `.aab` para Google Play Store), la **[Política de Privacidad](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Novedades v1.0.9 (Windows x64 + Android + Extensión)

- **Miniaturas reales de video en toda la lista (Android y Windows)**:
  - Vista previa remota instantánea mientras se descarga (`i.ytimg.com`, oEmbed, OpenGraph `og:image` / `twitter:image` y `poster` capturado desde el navegador).
  - Extracción automática de **fotograma local** desde el `.mp4` terminado (**Android**: `MediaMetadataRetriever` con caché LRU + disco; **Windows**: `ffmpeg.exe` silencioso `CREATE_NO_WINDOW` con caché local), incluyendo videos ya descargados previamente como `video_*.mp4`.
- **Nombres parciales inteligentes con respaldo limpio a `video.mp4`**:
  - Decodificación completa de entidades HTML y escapes JSON (incluyendo pares sustitutos UTF-16), limpieza de contadores de notificaciones/métricas y sufijos de red social, y corte limpio por límite de palabra (`<= 50` caracteres ASCII + `.mp4`).
  - Desbloqueo automático de nombres genéricos/placeholder en cola y respaldo directo a `video.mp4` (`video_1.mp4`, …) **únicamente** cuando la página no expone ningún título real.
- **Detector web y extensión Chrome/Edge v1.0.9 mejorados**:
  - Extracción de título cercano y `poster` en el navegador integrado de Android (`BrowserScreen`).
  - Selectores ampliados para Facebook, Instagram y X en la extensión MV3 (`content.js`).
- **Incluye todas las mejoras de v1.0.8 y anteriores**: extracción directa rápida H.264 en Facebook sin bloqueo inicial de `yt-dlp`, progreso real e inmediato en todas las barras (barra superior, notificación, tarjetas, `SegmentBar`, barra de tareas y tooltip de bandeja en Windows), renovación segura de enlaces expirados (`refresh_url`), opciones completas antes de iniciar cada descarga, apertura exacta del archivo recién descargado, notificaciones invasivas (`rayo_completed_invasive_v2`), conversión automática **H.264 + AAC** (`Media3 Transformer` / `ffmpeg.exe` incluido), historial persistente y alineación nativa **16 KB**.

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

### Android (`arm64-v8a`, Android 8.0+)
1. **Edición directa (completa):** descarga **`Rayo_1.0.9_Android_arm64.apk`** en tu teléfono, ábrelo desde Descargas y permite instalar apps desde esa fuente cuando Android lo solicite.
2. **Paquete Google Play Console:** **`Rayo_1.0.9_PlayStore.aab`** (sin `REQUEST_INSTALL_PACKAGES`, sin `USE_FULL_SCREEN_INTENT` ni descarga de YouTube).
3. **Kit Play Store:** **`PlayStore_Kit_Rayo_v1.0.9.zip`** (ficha, textos, icono 512×512 y gráfico 1024×500).

### Windows x64 (`ffmpeg.exe` incluido)
1. **`Rayo_1.0.9_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.9_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge v1.0.9):
   - Descomprime el ZIP en una carpeta fija.
   - Abre `chrome://extensions` o `edge://extensions`, activa **Modo de desarrollador** y pulsa **Cargar descomprimida** seleccionando esa carpeta (o recárgala si ya estaba instalada).

### Sumas criptográficas y privacidad
- **`SHA256SUMS.txt`** (sumas de verificación oficiales de los 6 paquetes).
- **Política de Privacidad:** [PRIVACY_POLICY.md](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)
- **Huella SHA-256 del certificado oficial de firma Android (RSA-4096 v2/v3):**
  `5751e7b802d1a6f88837ea7c988acb5697d756f24f9af64b8a8a805eb3b2aff8`

## Verificación de integridad (SHA-256)

En **Windows (PowerShell)**:

```powershell
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.9_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.9_Android_arm64.apk
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.9_PlayStore.aab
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
