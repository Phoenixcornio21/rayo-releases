# ⚡ Rayo — Instaladores Oficiales (Windows x64 + Android arm64)

**Rayo v1.0.4** es un acelerador de descargas de alto rendimiento para **Windows x64** y **Android (`arm64-v8a`)** desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge**, los **paquetes firmados para Android** (`.apk` directo y `.aab` para Google Play Store), la **[Política de Privacidad](https://github.com/Phoenixcornio21/rayo-releases/blob/main/PRIVACY_POLICY.md)** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Novedades v1.0.4 (Android)

- **Navegador e historial persistentes**: el `WebView` se mantiene vivo al cambiar de pestaña dentro de la app (`BrowserSessionHolder`) y el historial (hasta 150 visitas) se guarda cifrado localmente en `EncryptedSharedPreferences`, con buscador y botón **Borrar todo**.
- **Notificaciones de finalización y error**: canal dedicado `rayo_completed` con acciones rápidas **Abrir archivo** y **Ver en Rayo** al completar una descarga, aviso en caso de fallo y control en **Ajustes → Notificar al terminar descarga**.
- **Edición dual `direct` / `playstore`**:
  - **`Rayo_1.0.4_Android_arm64.apk`** (instalación directa): incluye todas las funciones y el auto-actualizador integrado.
  - **`Rayo_1.0.4_PlayStore.aab`** (Google Play Store): compilado sin `REQUEST_INSTALL_PACKAGES` ni descarga de YouTube para cumplir las políticas de Google Play.
- **Compatibilidad 16 KB page-size**: todas las librerías nativas `.so` del APK y AAB están alineadas a 16 KB (`align 2**14`).
- **Incluye todas las mejoras de v1.0.3**: extracción automática multi-paso (Facebook / portales de video sin sesión o con sesión local), corrección al eliminar descargas fallidas, píldora flotante `⚡ Rayo` en `<video>`, y los instaladores Windows/extensión v1.0.3 (sin cambios en el motor de escritorio).

## Características principales (Windows x64)

- **Motor multi-segmento adaptativo (hasta 128 conexiones)** con work-stealing y reanudación segura (`.rayopart`).
- **Descarga de videos y audio** de YouTube, TikTok, Vimeo, Twitch y +1.000 sitios (`yt-dlp` + `ffmpeg`) con avance en tiempo real y más de 170 códecs/formatos (8K/4K/1080p, AV1, VP9, HEVC, H.264, MP3 320 kbps, FLAC, WAV, OPUS).
- **Torrents y enlaces Magnet** con motor BitTorrent integrado (`aria2c`).
- **Multi-espejo, programador horario, estadísticas persistentes, temas y renovación de enlaces caducados** sin perder bytes descargados.
- **Control remoto móvil por Wi-Fi local** con código QR y PIN de 6 dígitos protegido contra fuerza bruta.
- **Extensión Chrome / Edge (MV3)** con mini-icono flotante aislado en *Closed Shadow DOM*, menú 1-clic y captura inteligente de portapapeles.
- **Edición Blindada**: protección anti-SSRF en redirecciones, anti-DNS-rebinding, anti-CSRF, anti-Zip-Slip, verificación SHA-256 obligatoria en actualizaciones y componentes (`yt-dlp`, `aria2c`), limpieza automática de cookies/tokens al completar, Mark-of-the-Web de Windows (`Zone.Identifier`) y protecciones PE/binarias de MSVC.

## Rayo Móvil para Android (`arm64-v8a`, Android 8.0+)

- **100 % nativo (Kotlin + Jetpack Compose Material 3)** con el mismo motor **`rayo-core` en Rust** vía JNI (`librayo_jni.so`, alineación de página **16 KB** y `RELRO` completo) y **`youtubedl-android 0.18.1`** (Python + `yt-dlp` + QuickJS + `FFmpeg 7.1.1` + `aria2c 1.37.0`).
- **Hoja flotante `Compartir` (`ShareReceiverActivity`)**: comparte enlaces para elegir calidad y descargar en 1 toque o **Enviar al PC**.
- **Navegador persistente con AdBlock + Sniffer + Historial**: intercepta archivos y flujos HLS/DASH en vivo pasando `Cookie`, `Referer` y `User-Agent`, mantiene la pestaña al cambiar de pantalla y conserva el historial cifrado.
- **Notificaciones inteligentes**: progreso en vivo con botón **Pausar todo**, y aviso al completar con **Abrir archivo** y **Ver en Rayo**.
- **Sincronización LAN con Rayo Windows**: autodescubrimiento `/24` del puerto `:47810` con PIN de 6 dígitos y credenciales protegidas en `EncryptedSharedPreferences`.
- **Descargas persistentes en Android 14/15/16**: servicio en primer plano (`dataSync`) con `WakeLock`/`WifiLock`, relevo vía `WorkManager`, modo **Solo Wi-Fi** y pausa automática con batería < 15 %.
- **Blindaje anti-ingeniería inversa**: verificación de firma oficial SHA-256 del APK dentro de Rust, detección de depurador/Frida/Xposed, R8 Full Mode, extractor `.zip` anti-Zip-Slip y auto-actualizador con verificación SHA-256 obligatoria (en edición directa).

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

### Android (`arm64-v8a`, Android 8.0+)
1. **Edición directa (completa):** descarga **`Rayo_1.0.4_Android_arm64.apk`** en tu teléfono, ábrelo desde Descargas y permite instalar apps desde esa fuente cuando Android lo solicite.
2. **Paquete Google Play Console:** **`Rayo_1.0.4_PlayStore.aab`** (sin `REQUEST_INSTALL_PACKAGES` ni descarga de YouTube).
3. Para vincular con tu PC: en Rayo Windows activa **Control remoto móvil** (Wi-Fi local, puerto `:47810`), y en Rayo Móvil entra a la pestaña **PC**, busca tu equipo en la red o ingresa la IP y el **PIN de 6 dígitos**.

### Windows x64
1. **`Rayo_1.0.3_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.3_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge):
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
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.3_x64-setup.exe
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.4_Android_arm64.apk
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.4_PlayStore.aab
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
