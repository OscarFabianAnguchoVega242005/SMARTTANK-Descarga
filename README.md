# SmartTank · Descarga

Página de descarga de **SmartTank**, sistema IoT de monitoreo del nivel de agua en tanques domésticos (ESP32 + sensor ultrasónico HC-SR04 + app Flutter).

Proyecto de grado · Ingeniería Informática · Corporación Universitaria Autónoma de Nariño, extensión Villavicencio.

Sitio: https://smarttank-descarga.vercel.app

## Contenido

| Archivo | Descripción |
|---|---|
| `index.html` | Landing page (HTML, CSS y JS en un solo archivo). Lee versión y tamaño de la última release. |
| `api/descargar.mjs` | Función de Vercel: `/descargar` entrega el `SmartTank.apk` de la última release desde este dominio. |
| `vercel.json` | Reescribe `/descargar` → `/api/descargar`. |
| `.github/workflows/sync-apk-version.yml` | Al publicar una release, lee el APK y pone el título `SmartTank X.Y.Z` y sube `SmartTank.apk.sha256`. |
| `img/` | Ícono y capturas de la app |

El APK **no** se guarda en el repositorio: se publica en [Releases](https://github.com/OscarFabianAnguchoVega242005/SMARTTANK-Descarga/releases).

## Publicar una versión nueva del APK

1. En `smarttank-app`, sube `version:` en `pubspec.yaml` (p. ej. `1.0.3+4`) y compila:
   `flutter build apk --release --target-platform android-arm,android-arm64`
2. Crea la release adjuntando el APK con el nombre exacto `SmartTank.apk`:
   ```
   cp build/app/outputs/flutter-apk/app-release.apk SmartTank.apk
   gh release create v1.0.3 SmartTank.apk -R OscarFabianAnguchoVega242005/SMARTTANK-Descarga --title "SmartTank 1.0.3" --notes "Qué cambió"
   ```
   (o desde la web: *Releases → Draft a new release*, arrastrando `SmartTank.apk`).
3. Listo. La página y el botón de descarga toman la release nueva solos; no hay que hacer commit.
