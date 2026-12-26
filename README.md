# ⚡ Rayo — Instaladores Oficiales (Windows x64 + Android arm64)

**Rayo v1.0.6** es un acelerador de descargas de alto rendimiento para **Windows x64** y **Android (`arm64-v8a`)** desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge**, los **paquetes firmados para Android** (`.apk` directo y `.aab` para Google Play Store), la **[Política de Privacidad](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Novedades v1.0.6 (Windows x64 + Android + Extensión)

- **Descargas automáticas por defecto en Rayo**:
  - **Windows x64**: `askBeforeDownload: false` y `startWithWindows: true` por defecto (con migración única `autoDefaultsV106`), asociación nativa de archivos `.torrent` (`fileAssociations` + `HKCU\Software\Classes`) y protocolo `magnet:`, e inicio directo desde argumentos CLI.
  - **Extensión Chrome/Edge v1.0.6**: `minSizeMB: 0` por defecto (captura incluso archivos `< 1 MB` y flujos `application/*`), pausa inmediata del navegador antes de enviar a Rayo (con reanudación si Rayo está cerrado) e insignia **`⚡ TORRENT`** con envío directo para `magnet:`.
  - **Android**: nuevos filtros `ACTION_VIEW`/`ACTION_SEND` para enlaces `http`/`https`, MIME descargables, `magnet:` y `.torrent` locales; opción **`Iniciar descargas automáticamente`** (`autoStartDownloads: true`) con barra auto-cerrable y cambio rápido de calidad; botón en Ajustes para configurar Rayo como gestor de enlaces por defecto.
- **Notificaciones invasivas al completar cada descarga**:
  - **Android**: nuevo canal **`rayo_completed_invasive_v2`** (`IMPORTANCE_HIGH`, sonido, vibración doble, luces LED y visibilidad pública), vibración inmediata, **modal emergente en la app** con botones **`Abrir archivo`**, **`Compartir`** y **`Aceptar`**, y banner si las notificaciones del sistema están bloqueadas (sin `USE_FULL_SCREEN_INTENT` para cumplimiento Google Play).
  - **Windows + Chrome/Edge**: toast nativo con sonido, `show_main` + destello crítico de barra de tareas, **modal emergente con timbre WebAudio** y notificaciones persistentes (`requireInteraction: true`) en Chrome/Edge con acciones **`Abrir archivo`** y **`Mostrar en carpeta`**.
- **Incluye todas las mejoras de v1.0.5 y anteriores**: sanitización estricta de vídeos (`<= 50` ASCII + `.mp4`), priorización **H.264 + AAC**, conversión automática post-descarga (`Media3 Transformer` / `ffmpeg.exe` incluido), navegador e historial persistentes y alineación nativa **16 KB**.

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

### Android (`arm64-v8a`, Android 8.0+)
1. **Edición directa (completa):** descarga **`Rayo_1.0.6_Android_arm64.apk`** en tu teléfono, ábrelo desde Descargas y permite instalar apps desde esa fuente cuando Android lo solicite.
2. **Paquete Google Play Console:** **`Rayo_1.0.6_PlayStore.aab`** (sin `REQUEST_INSTALL_PACKAGES`, sin `USE_FULL_SCREEN_INTENT` ni descarga de YouTube).
3. **Kit Play Store:** **`PlayStore_Kit_Rayo_v1.0.6.zip`** (ficha, textos, icono 512×512 y gráfico 1024×500).

### Windows x64 (`ffmpeg.exe` incluido)
1. **`Rayo_1.0.6_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.6_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge v1.0.6):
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
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.6_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.6_Android_arm64.apk
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.6_PlayStore.aab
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
