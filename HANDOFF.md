# HANDOFF - ClimaDesk

_Última actualización: 2026-12-03_

## Objetivo
Kiosk de clima multi-dispositivo (WebView Android). Variantes: `main`, tablets Color/Mono E-Ink, Lite (Redmi 4X) e-ink y Lite Apple feel.

## Estado
- Hecho: variante **Apple Weather soft** en rama **`redmi4x-lite-apple`** (`1.8.5-lite` / `versionCode` 15). Spec: `docs/superpowers/specs/2026-12-03-lite-apple-weather-soft-design.md`. APK local `apks/Climadesk-Lite-v1.8.5.apk` enviada al Redmi.
- Rama **`redmi4x-lite`**: se mantiene la Lite anterior (estilo e-ink / SwitchBot), sin este restyle.
- Pendiente: feedback en dispositivo; si se consolida Apple, opcional Release o portar a otras ramas.
- Bloqueos / dudas: ninguno.

## Decisiones tomadas
- Apple feel solo en Lite, en rama aparte (`redmi4x-lite-apple`) para no borrar la Lite anterior.
- Estilo Weather iOS, **solo piel** (mismos bloques); sin glass/`backdrop-filter`.
- Reloj SVG 7-segment se mantiene.

## Archivos y carpetas clave
- `kiosk-app/app/src/main/assets/index.html`: UI (tokens soft en rama apple).
- `docs/superpowers/specs/2026-12-03-lite-apple-weather-soft-design.md`: spec del restyle.
- Ramas: `redmi4x-lite-apple` (Weather soft), `redmi4x-lite` (Lite previa), tablets Color/Mono, `main`.

## Cómo verificar / retomar
```powershell
git checkout redmi4x-lite-apple
cd kiosk-app; .\gradlew.bat assembleDebug
# APK: apks/Climadesk-Lite-v1.8.5.apk → push a Redmi 6f207ef7d440
# Lite anterior:
git checkout redmi4x-lite
```

## Riesgos
- Mismo `applicationId` en Lite e-ink y Apple: instalar una sustituye a la otra en el dispositivo.

## Historial
- 2026-12-03: Rama `redmi4x-lite-apple` con piel Weather soft; `redmi4x-lite` intacta.
