# ClimaDesk — APK universal multi-dispositivo

_Fecha: 2026-12-05 · Base: `tablet-galaxy-tab2-color-apple`_

## Objetivo

Una sola APK instalable en móvil (Redmi), tablet antigua (Tab 2) y tablet moderna, con selector Original / Apple Feel.

## Decisiones

- Base UI: layout Tab Color (3 columnas: reloj+clima / métricas / 7 días) — el más completo.
- Adaptación: CSS responsivo + márgenes (no `gap` flex) para WebView antiguo.
- Pieles: `climadesk_skin` = `original` | `apple` (default original).
- Tipografía opcional: Apple Soft (Inter Display).
- Escalado: `html` font-size según ancho/alto; modo compacto en pantallas bajas.
- Portrait: columnas apiladas con scroll.
- Fuera de alcance ahora: absorber Mono e-ink como tercera piel; product flavors Gradle; subir targetSdk para Play Store.

## Verificación

- Preview 1280×800 (tablet), 1280×720 (Redmi landscape), 720×1280 (portrait).
- APK en Tab y Redmi.
