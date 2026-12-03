# HANDOFF - ClimaDesk

_Última sesión: 2026-12-03 — Apple Weather soft en Lite (rama nueva)_

## Objetivo
Kiosk de clima multi-dispositivo (WebView Android). Variantes: `main`, tablets Color/Mono E-Ink, Lite e-ink (`redmi4x-lite`) y Lite Apple feel (`redmi4x-lite-apple`).

## Estado
- Hecho: piel **Apple Weather soft** en rama **`redmi4x-lite-apple`** (`9c60d9a`, pusheada). Versión `1.8.5-lite` / `versionCode` 15. Spec: `docs/superpowers/specs/2026-12-03-lite-apple-weather-soft-design.md`. APK local `apks/Climadesk-Lite-v1.8.5.apk` empujada al Redmi (`6f207ef7d440`); instalador abierto (MIUI bloquea `adb install`).
- Rama **`redmi4x-lite`** (`da32b88`): Lite anterior intacta (estilo e-ink / SwitchBot).
- Pendiente: confirmar en el Redmi si se queda con Apple; si sí, opcional Release o seguir afinando (reloj tipográfico = enfoque 3).
- Bloqueos / dudas: ninguno.

## Decisiones tomadas
- Apple feel solo en Lite, en rama aparte para no borrar la Lite anterior.
- Estilo Weather iOS, **solo piel** (mismos bloques); sin glass/`backdrop-filter` (Android 7).
- Reloj SVG 7-segment se mantiene en esta prueba.

## Archivos y carpetas clave
- `kiosk-app/app/src/main/assets/index.html`: UI (tokens soft en esta rama).
- `docs/superpowers/specs/2026-12-03-lite-apple-weather-soft-design.md`: spec del restyle.
- `apks/Climadesk-Lite-v1.8.5.apk`: build local (gitignored).
- Ramas: `redmi4x-lite-apple` ← sesión actual; `redmi4x-lite`; tablets Color/Mono; `main` (HANDOFF/ROADMAP más amplios del 2026-11-19).

## Cómo verificar / retomar
```powershell
git checkout redmi4x-lite-apple
cd kiosk-app; .\gradlew.bat assembleDebug
# Push al Redmi si hace falta:
adb -s 6f207ef7d440 push apks\Climadesk-Lite-v1.8.5.apk /sdcard/Download/ClimaDesk-Lite.apk
adb -s 6f207ef7d440 shell "am start -a android.intent.action.VIEW -d 'file:///sdcard/Download/ClimaDesk-Lite.apk' -t 'application/vnd.android.package-archive'"
# Lite e-ink anterior:
git checkout redmi4x-lite
```

## Riesgos
- Mismo `applicationId` (`es.climadesk.app`): instalar Apple o Lite e-ink sustituye a la otra en el dispositivo.

## Historial
- 2026-12-03: `redmi4x-lite-apple` Weather soft; commit/push; APK 1.8.5-lite al Redmi; `redmi4x-lite` intacta.
- 2026-11-19: arreglo red/UA/reintentos (detalle en HANDOFF de `main`).
