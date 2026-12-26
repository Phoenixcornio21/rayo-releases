# Política de Privacidad — Rayo & Rayo Móvil

**Última actualización:** 26 de diciembre de 2026  
**Titular / Desarrollador:** Michael Valencia Ferreyra — **Satélite Pro (`SATELITE TRANSFER S.A.C.`)**, Lima, Perú.

## 1. Principio de privacidad local
**Rayo** y **Rayo Móvil** (`com.satelitepro.rayo`) funcionan **100 % en el dispositivo del usuario**. No contamos con servidores propios, no creamos cuentas de usuario, no mostramos publicidad ni vendemos, alquilamos ni compartimos datos personales con terceros.

## 2. Datos tratados localmente en el dispositivo
Toda la información generada por la app permanece almacenada exclusivamente en el almacenamiento privado del teléfono (cifrada mediante `EncryptedSharedPreferences` / Android Keystore cuando corresponde):
- **Cola y registro de descargas**: enlaces, nombres de archivo, tamaño y estado para permitir pausar, reanudar y notificar al terminar.
- **Historial del navegador integrado**: últimas URLs y títulos visitados (máximo 150 entradas), administrable y borrable por el usuario en cualquier momento desde el icono **Historial → Borrar todo**.
- **Cookies de sesión del navegador integrado**: gestionadas localmente por el `WebView` del sistema Android para permitir que el usuario descargue archivos o videos accesibles desde su propia sesión. Se limpian de la cola en disco al finalizar la descarga.
- **Configuración de emparejamiento LAN (`Mi PC`)**: dirección IP local y PIN de 6 dígitos usados únicamente dentro de la red Wi-Fi privada del usuario para comunicarse con Rayo Windows.

## 3. Permisos utilizados en Android
- `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`: realizar las descargas solicitadas por el usuario y comprobar el modo *Solo Wi-Fi*.
- `WAKE_LOCK`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`: mantener activas las descargas en segundo plano o con la pantalla apagada.
- `POST_NOTIFICATIONS`: mostrar el progreso en vivo y avisar cuando una descarga finaliza o presenta un error.
- `WRITE_EXTERNAL_STORAGE` (solo Android 9 o inferior): guardar descargas en la carpeta pública `Descargas/Rayo`.

## 4. Cumplimiento y terceros
Al navegar o descargar contenido desde sitios de terceros, la conexión se realiza directamente entre el dispositivo del usuario y el servidor elegido, sujeto a los términos y políticas de privacidad de dicho sitio. La edición de Google Play Store no permite descargar contenido de YouTube ni incluye instaladores externos de APKs.

## 5. Control del usuario y eliminación de datos
El usuario puede borrar cualquier descarga (y su archivo), eliminar el historial completo del navegador o desinstalar la aplicación para eliminar inmediatamente todos los datos locales.

## 6. Contacto
**Michael Valencia Ferreyra — Satélite Pro (`SATELITE TRANSFER S.A.C.`)**  
GitHub oficial de soporte y versiones: https://github.com/Phoenixcornio21/rayo-releases
