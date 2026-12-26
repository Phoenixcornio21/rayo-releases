# ⚡ Rayo — Instaladores Oficiales para Windows

**Rayo v1.0.0** es un acelerador de descargas de alto rendimiento para Windows desarrollado por **Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**.

> Este repositorio distribuye únicamente **instaladores compilados oficiales**, la **extensión para Chrome/Edge** y los **hashes criptográficos SHA-256** para el sistema de actualizaciones automáticas. El código fuente es propietario y privado.

## Características principales

- **Motor multi-segmento adaptativo (hasta 128 conexiones)** con work-stealing y reanudación segura (`.rayopart`).
- **Descarga de videos y audio** de YouTube, TikTok, Vimeo, Twitch y +1.000 sitios (`yt-dlp` + `ffmpeg`) con avance en tiempo real y más de 170 códecs/formatos (8K/4K/1080p, AV1, VP9, HEVC, H.264, MP3 320 kbps, FLAC, WAV, OPUS).
- **Torrents y enlaces Magnet** con motor BitTorrent integrado (`aria2c`).
- **Multi-espejo, programador horario, estadísticas persistentes, temas y renovación de enlaces caducados** sin perder bytes descargados.
- **Control remoto móvil por Wi-Fi local** con código QR y PIN de 6 dígitos protegido contra fuerza bruta.
- **Extensión Chrome / Edge (MV3)** con mini-icono flotante aislado en *Closed Shadow DOM*, menú 1-clic y captura inteligente de portapapeles.
- **Edición Blindada v1.0.0**: protección anti-SSRF en redirecciones, anti-DNS-rebinding, anti-CSRF, anti-Zip-Slip, verificación SHA-256 obligatoria en actualizaciones y componentes (`yt-dlp`, `aria2c`), limpieza automática de cookies/tokens al completar, Mark-of-the-Web de Windows (`Zone.Identifier`) y protecciones PE/binarias de MSVC.

## Descarga e instalación

Ve a la sección **[Releases](https://github.com/Phoenixcornio21/rayo-releases/releases/latest)** y descarga:

1. **`Rayo_1.0.0_x64-setup.exe`** (recomendado, instalador NSIS para el usuario actual) o **`Rayo_1.0.0_x64_es-ES.msi`**.
   - Si Windows SmartScreen muestra un aviso de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.
2. **`Rayo-extension-chrome-edge.zip`** (extensión para Chrome/Edge):
   - Descomprime el ZIP en una carpeta fija.
   - Abre `chrome://extensions` o `edge://extensions`, activa **Modo de desarrollador** y pulsa **Cargar descomprimida** seleccionando esa carpeta (o recárgala si ya estaba instalada).
3. **`SHA256SUMS.txt`** (sumas de verificación oficiales).

## Verificación de integridad (SHA-256)

En PowerShell, dentro de la carpeta donde descargaste los archivos:

```powershell
Get-FileHash -Algorithm SHA256 .\Rayo_1.0.0_x64-setup.exe
Get-Content .\SHA256SUMS.txt
```

El hash obtenido debe coincidir exactamente con el valor listado en `SHA256SUMS.txt`.

## Créditos y derechos de autor

- **Desarrollado por:** Michael Valencia Ferreyra
- **Empresa / Marca:** Satélite Pro · SATELITE TRANSFER S.A.C.
- **Copyright © 2026 Michael Valencia Ferreyra · SATELITE TRANSFER S.A.C. Todos los derechos reservados.**
