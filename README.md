# ⚡ Rayo — Instaladores Oficiales (Windows x64 + Android arm64)

**Rayo v1.0.7** es un acelerador de descargas de alto rendimiento para **Windows x64** y **Android (`arm64-v8a`)** desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge**, los **paquetes firmados para Android** (`.apk` directo y `.aab` para Google Play Store), la **[Política de Privacidad](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Novedades v1.0.7 (Windows x64 + Android + Extensión)

- **Opciones completas antes de iniciar cada descarga (manteniendo a Rayo como interceptor por defecto)**:
  - **Android (`ShareOptionsSheet` + `BrowserScreen` + `AddDownloadSheet`)**: al compartir un enlace hacia Rayo o iniciar una descarga desde el navegador integrado ya no arranca de inmediato; ahora se muestra la hoja completa con **auto-análisis (`probe`)**, selector de **calidad de vídeo (MP4 H.264) y solo audio**, **nombre editable**, **conexiones simultáneas `1–128` con chips rápidos (`4`, `16`, `32`, `64`, `128`) y deslizador**, además de **espejos, SHA-256/MD5, añadir en pausa** y envío a PC emparejado. En Ajustes puedes activar/desactivar *"Preguntar calidad y conexiones antes de descargar"*.
  - **Windows x64 + Extensión Chrome/Edge v1.0.7**: `askBeforeDownload: true` por defecto (migración única `autoDefaultsV107`) con `minSizeMB: 0` e intercepción automática activa; la extensión envía `direct: false` en descargas interceptadas, menú contextual y envío manual para abrir el diálogo completo de Rayo con chips rápidos de conexiones (`4`/`8`, `16`, `32`, `64`, `128`). Además, las alertas emergentes de completado muestran siempre solo la última descarga completada.
- **Apertura exacta del archivo recién descargado**:
  - **Motor Rust (`naming.rs` + `video.rs`)**: desambiguación de URLs con barras finales y rutas genéricas (`watch`, `video`, `story`, `reel`, `shorts`, etc.) mediante parámetros (`v`, `video_id`, `story_fbid`, `fbid`, `viewkey`, `id`, `clip`), rutas únicas garantizadas (`unique_video_path` / `unique_path`) para evitar que `yt-dlp` o el respaldo de Facebook reutilicen archivos antiguos, y `--concurrent-fragments` ampliado hasta `32`.
  - **Android (`FileOpener.kt` + `RayoRepository.kt` + `RayoDownloadService.kt`)**: persistencia de ruta/nombre final exactos (`final_path_$id` / `final_name_$id`) sin eliminar archivos locales `> 32 MB` tras exportar a `MediaStore`, prioridad `FileProvider` con `ClipData`, `FLAG_ACTIVITY_NEW_TASK | FLAG_ACTIVITY_CLEAR_TOP`, `Intent.identifier` único (API 29+) y códigos `PendingIntent` sin colisiones para impedir que reproductores OEM reutilicen un vídeo visto anteriormente.
- **Incluye todas las mejoras de v1.0.6 y anteriores**: asociación `.torrent`/`magnet:`, notificaciones invasivas (`rayo_completed_invasive_v2`, vibración, modal + timbre WebAudio + alertas persistentes en extensión), sanitización estricta de vídeos (`<= 50` ASCII + `.mp4`), priorización **H.264 + AAC**, conversión automática (`Media3 Transformer` / `ffmpeg.exe` incluido), historial persistente y alineación nativa **16 KB**.

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

### Android (`arm64-v8a`, Android 8.0+)
1. **Edición directa (completa):** descarga **`Rayo_1.0.7_Android_arm64.apk`** en tu teléfono, ábrelo desde Descargas y permite instalar apps desde esa fuente cuando Android lo solicite.
2. **Paquete Google Play Console:** **`Rayo_1.0.7_PlayStore.aab`** (sin `REQUEST_INSTALL_PACKAGES`, sin `USE_FULL_SCREEN_INTENT` ni descarga de YouTube).
3. **Kit Play Store:** **`PlayStore_Kit_Rayo_v1.0.7.zip`** (ficha, textos, icono 512×512 y gráfico 1024×500).

### Windows x64 (`ffmpeg.exe` incluido)
1. **`Rayo_1.0.7_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.7_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge v1.0.7):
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
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.7_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.7_Android_arm64.apk
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.7_PlayStore.aab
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
