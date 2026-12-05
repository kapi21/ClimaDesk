# HANDOFF - ClimaDesk

_Última sesión: 2026-12-05 — APK universal 2.0.3_

## Objetivo
Kiosk de clima multi-dispositivo (WebView Android). **Una APK** adaptable a móvil/tablet con pieles Original / Apple Feel.

## Estado
- Hecho: base universal en rama **`tablet-galaxy-tab2-color-apple`**, versión **2.0.3** (`versionCode` 23). Layout Tab Color + responsive (`data-vp`) + skins + Inter (Apple Soft) + márgenes WebView-safe. Redmi validado (reloj compacto).
- Specs: `docs/superpowers/specs/2026-12-05-universal-apk-design.md`, `docs/superpowers/specs/2026-12-05-tablet-color-skin-selector-design.md`.
- APK local: `apks/Climadesk-v2.0.3.apk` (gitignored). Empujada al Redmi (`6f207ef7d440`).
- Pendiente: probar en Tab Color cuando esté conectada; opcional piel Mono; limpiar ramas/stash Lite; `targetSdk` si Play Store.
- Bloqueos: ninguno.

## Decisiones tomadas
- Base = layout Tab Color (más completo); móvil se adapta con `data-vp` (`tablet` / `phone` / `phone-short`).
- Espaciado Apple con **márgenes** (WebView viejo no respeta `gap` flex).
- Tipografía opcional Apple Soft = Inter Display (TTF embebidos).
- `minSdk 21`; `supports-screens` all; `textZoom` fijo a 100.

## Archivos y carpetas clave
- `kiosk-app/app/src/main/assets/index.html`
- `kiosk-app/app/src/main/assets/fonts/InterDisplay-*.ttf`
- `kiosk-app/app/build.gradle.kts` → 2.0.3
- `kiosk-app/app/src/main/AndroidManifest.xml`

## Cómo verificar / retomar
```powershell
git checkout tablet-galaxy-tab2-color-apple
cd kiosk-app; .\gradlew.bat assembleDebug
adb -s <device> push apks\Climadesk-v2.0.3.apk /sdcard/Download/ClimaDesk.apk
adb -s <device> shell "am start -a android.intent.action.VIEW -d 'file:///sdcard/Download/ClimaDesk.apk' -t 'application/vnd.android.package-archive'"
```

## Riesgos
- Mismo `applicationId` (`es.climadesk.app`): esta APK sustituye Lite/Tab anteriores en el dispositivo.
- Stash pendiente: `stash@{0}` WIP de `redmi4x-lite-apple` (ya absorbido en espíritu; se puede dropear tras confirmar).

## Historial
- 2026-12-05: universal 2.0.3; skins; Inter; responsive Redmi/Tab; commit en `tablet-galaxy-tab2-color-apple`.
- 2026-12-03: Lite Apple en `redmi4x-lite-apple`.
