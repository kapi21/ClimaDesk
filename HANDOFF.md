# HANDOFF - ClimaDesk

_Última sesión: 2026-12-05 — APK universal 2.0.3 publicada + README/capturas en GitHub_

## Objetivo
Kiosk de clima multi-dispositivo (WebView Android). **Una APK** adaptable a móvil/tablet con pieles Original / Apple Feel.

## Estado
- Hecho: APK universal **2.0.3** (`versionCode` 23) en rama **`tablet-galaxy-tab2-color-apple`** (pusheada). Layout Tab Color + responsive (`data-vp`) + skins Original/Apple + Inter Soft + márgenes WebView-safe. Validada en Redmi y Tab Color. Release GitHub con APK + pantallazos. README de **main** actualizado (home del repo).
- Specs: `docs/superpowers/specs/2026-12-05-universal-apk-design.md`, `docs/superpowers/specs/2026-12-05-tablet-color-skin-selector-design.md`, `docs/superpowers/specs/2026-12-05-lite-skin-selector-design.md`.
- APK local: `apks/Climadesk-v2.0.3.apk` (gitignored).
- Release: https://github.com/kapi21/ClimaDesk/releases/tag/v2.0.3
- Capturas: `docs/tablet-preview.png`, `docs/redmi-preview.png`
- Pendiente: opcional piel Mono e-ink; limpiar ramas/stash Lite; subir `targetSdk` si Play Store; valorar merge completo de la feature a `main` (ahora main solo tiene README/docs, no el código 2.0.3).
- Bloqueos: ninguno.

## Decisiones tomadas
- Base = layout Tab Color (más completo); móvil se adapta con `data-vp` (`tablet` / `phone` / `phone-short`).
- Espaciado Apple con **márgenes** (WebView viejo no respeta `gap` flex).
- Tipografía opcional Apple Soft = Inter Display (TTF embebidos).
- Skin por defecto = Original; cambio de skin → `localStorage` + reload.
- `minSdk 21`; `supports-screens` all; `textZoom` fijo a 100.
- README público en `main`; código 2.0.3 vive en `tablet-galaxy-tab2-color-apple` hasta merge.

## Archivos y carpetas clave
- `kiosk-app/app/src/main/assets/index.html` — UI + skins + responsive
- `kiosk-app/app/src/main/assets/fonts/InterDisplay-*.ttf`
- `kiosk-app/app/build.gradle.kts` → 2.0.3 / code 23
- `kiosk-app/app/src/main/AndroidManifest.xml`
- `README.md`, `docs/*-preview.png`

## Cómo verificar / retomar
```powershell
git checkout tablet-galaxy-tab2-color-apple
cd kiosk-app; .\gradlew.bat assembleDebug
adb -s <device> push apks\Climadesk-v2.0.3.apk /sdcard/Download/ClimaDesk.apk
adb -s <device> shell "am start -a android.intent.action.VIEW -d 'file:///sdcard/Download/ClimaDesk.apk' -t 'application/vnd.android.package-archive'"
```
Dispositivos usados: Redmi `6f207ef7d440`, Tab Color `c32063e15928a6f`.

## Riesgos
- Mismo `applicationId` (`es.climadesk.app`): esta APK sustituye Lite/Tab anteriores en el dispositivo.
- Stash pendiente: `stash@{0}` WIP de `redmi4x-lite-apple` (ya absorbido en espíritu; se puede dropear tras confirmar).
- `main` no contiene aún el código de 2.0.3 (solo docs/README); clonar solo `main` no da la APK universal.

## Historial
- 2026-12-05: universal 2.0.3; skins; Inter; responsive Redmi/Tab; release + README/capturas en main y en el release.
- 2026-12-03: Lite Apple en `redmi4x-lite-apple`.
