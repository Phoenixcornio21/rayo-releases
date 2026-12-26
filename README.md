# ⚡ Rayo — Instaladores Oficiales (Windows x64 + Android arm64)

**Rayo v1.0.8** es un acelerador de descargas de alto rendimiento para **Windows x64** y **Android (`arm64-v8a`)** desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge**, los **paquetes firmados para Android** (`.apk` directo y `.aab` para Google Play Store), la **[Política de Privacidad](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Novedades v1.0.8 (Windows x64 + Android + Extensión)

- **Extracción directa rápida en Facebook sin bloqueo inicial de `yt-dlp`**:
  - En ambos sistemas (**Android** y **Windows x64**), el motor intenta primero la extracción directa **MP4 H.264** en paralelo (`DESKTOP_CHROME_UA` + `facebookexternalhit/1.1` con preferencia HD/SD según calidad elegida) antes de lanzar `yt-dlp`, evitando la espera inicial de 15–30 segundos.
  - Se eliminó la consulta síncrona bloqueante `probe_video` al arrancar cada descarga en `Manager::run_item` y se añadieron metadatos en vivo (`RAYO_META|` + oEmbed + `--no-quiet` + `--progress-delta 0.1`) para actualizar nombre y tamaño real apenas inicia el flujo.
- **Progreso real e inmediato en todas las barras (Android y Windows)**:
  - **Android**: barra superior (`MainActivity`) y notificación del servicio (`RayoDownloadService`) muestran `%`, bytes acumulados, velocidad, estado (`Conectando…`, `Procesando…`) e indicador animado determinado/indeterminado de `3dp`, incluso cuando el servidor aún no informa tamaño total. Sondeo más ágil (`350ms` activo / `450ms` en notificación) y `SegmentBar` indeterminada en tarjetas (`DownloadsScreen`).
  - **Windows x64**: barra superior (`TitleBar` + `App.tsx`) con línea inferior animada de `2px`, tabla (`DownloadList`) con estados activos claros, **barra de progreso nativa en la barra de tareas de Windows** (`ProgressBarState` normal/indeterminado) y **tooltip en vivo en el icono de bandeja**.
- **Mayor estabilidad al renovar enlaces expirados**:
  - Despertar inmediato del bucle segmentado al cancelar (`stop.cancelled()`) y limpieza diferida de validadores `ETag`/`Last-Modified` (`clear_validators_on_cancel`) al cerrar la descarga anterior en `refresh_url`, evitando reiniciar descargas desde cero.
- **Incluye todas las mejoras de v1.0.7 y anteriores**: opciones completas antes de iniciar cada descarga, apertura exacta del archivo recién descargado, asociación `.torrent`/`magnet:`, notificaciones invasivas (`rayo_completed_invasive_v2`), sanitización estricta (`<= 50` ASCII + `.mp4`), priorización **H.264 + AAC**, conversión automática (`Media3 Transformer` / `ffmpeg.exe` incluido), historial persistente y alineación nativa **16 KB**.

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

### Android (`arm64-v8a`, Android 8.0+)
1. **Edición directa (completa):** descarga **`Rayo_1.0.8_Android_arm64.apk`** en tu teléfono, ábrelo desde Descargas y permite instalar apps desde esa fuente cuando Android lo solicite.
2. **Paquete Google Play Console:** **`Rayo_1.0.8_PlayStore.aab`** (sin `REQUEST_INSTALL_PACKAGES`, sin `USE_FULL_SCREEN_INTENT` ni descarga de YouTube).
3. **Kit Play Store:** **`PlayStore_Kit_Rayo_v1.0.8.zip`** (ficha, textos, icono 512×512 y gráfico 1024×500).

### Windows x64 (`ffmpeg.exe` incluido)
1. **`Rayo_1.0.8_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.8_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge v1.0.8):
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
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.8_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.8_Android_arm64.apk
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.8_PlayStore.aab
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
