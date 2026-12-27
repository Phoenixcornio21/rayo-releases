# ⚡ Rayo — Instaladores Oficiales (Windows x64 + Android arm64)

**Rayo v1.0.10** es un acelerador de descargas de alto rendimiento para **Windows x64** y **Android (`arm64-v8a`)** desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge**, los **paquetes firmados para Android** (`.apk` directo y `.aab` para Google Play Store), la **[Política de Privacidad](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Novedades v1.0.10 (Windows x64 + Android + Extensión)

- **Persistencia blindada ante cierre, kill del sistema y reinicio del teléfono**:
  - Escritura atómica síncrona con `fsync` en cada cambio de estado/cola y respaldo espejo `descargas.bak` actualizado atómicamente con la última generación confirmada.
  - Carga resiliente elemento por elemento (una entrada dañada o `speed: null` jamás borra el resto del historial).
  - Precarga instantánea (**0 ms**) de historial, cola y archivos completados en Android antes de inicializar `yt-dlp`/Python; caché singleton de `SecurePrefs`; espejos atómicos locales (`browser_history.json`, `final_files.json`); hooks `onStop`/`onTaskRemoved`/`onDestroy`; y receptor `BOOT_COMPLETED` (`BootReceiver` + `ContinuationWorker` con restricción de red conectada) para reanudar la cola tras reiniciar el teléfono.
- **Protección total contra descargas duplicadas concurrentes**:
  - Deduplicación automática de enlaces, videos, `magnet:` y `.torrent` idénticos activos o en cola (aviso *"Ya está en descarga"* en Android y Windows).
  - Directorios temporales aislados `.rayo_work_<id>` por cada trabajo de video (eliminando colisiones de `yt-dlp`, cookie jars y descargas directas de Facebook).
  - Reserva atómica de rutas únicas bajo lock en `rayo-core` (HTTP y Video) y `Mutex` post-descarga en `VideoCompatibilityProcessor` (Android) para que dos descargas simultáneas con el mismo nombre jamás colisionen ni marquen error.
- **Incluye todas las mejoras de v1.0.9 y anteriores**: miniaturas reales de video, nombres parciales inteligentes con respaldo limpio a `video.mp4`, extracción directa rápida H.264 en Facebook, progreso en tiempo real en todas las barras, renovación segura de enlaces expirados (`refresh_url`), opciones completas antes de iniciar cada descarga, apertura exacta del archivo recién descargado, notificaciones invasivas (`rayo_completed_invasive_v2`), conversión automática **H.264 + AAC** (`Media3 Transformer` / `ffmpeg.exe` incluido), extensión Chrome/Edge v1.0.10 y alineación nativa **16 KB**.

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

### Android (`arm64-v8a`, Android 8.0+)
1. **Edición directa (completa):** descarga **`Rayo_1.0.10_Android_arm64.apk`** en tu teléfono, ábrelo desde Descargas y permite instalar apps desde esa fuente cuando Android lo solicite.
2. **Paquete Google Play Console:** **`Rayo_1.0.10_PlayStore.aab`** (sin `REQUEST_INSTALL_PACKAGES`, sin `USE_FULL_SCREEN_INTENT` ni descarga de YouTube). *(El Kit Play Store con textos e imágenes está disponible en la release v1.0.9.)*

### Windows x64 (`ffmpeg.exe` incluido)
1. **`Rayo_1.0.10_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.10_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge v1.0.10):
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
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.10_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.10_Android_arm64.apk
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.10_PlayStore.aab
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
