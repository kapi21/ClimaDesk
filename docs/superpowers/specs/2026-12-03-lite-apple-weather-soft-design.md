# ClimaDesk Lite — Apple Weather soft (piel)

_Fecha: 2026-12-03 · Rama: `redmi4x-lite` · Alcance: solo CSS/tokens_

## Objetivo

Dar a la variante Lite (Redmi 4X) un look cercano a **Weather de iOS** sin cambiar layout, datos ni el reloj SVG de 7 segmentos.

## Decisiones

- Variante: solo Lite (prueba).
- Estilo: Weather iOS (tipografía ligera, aire, cards suaves).
- Profundidad: **solo piel** (mismos bloques/HTML).
- Enfoque: **Weather soft** — sin glass/`backdrop-filter` (WebView Android 7).
- Reloj 7-segment: se mantiene.

## Sistema visual

| Token | Día | Noche |
|-------|-----|-------|
| `--bg` | `#F2F2F7` | `#000000` |
| `--card-bg` | `#FFFFFF` | `#1C1C1E` |
| `--tile-bg` | `#F2F2F7` | `#2C2C2E` |
| `--border-ink` | `#C6C6C8` | `#38383A` |
| `--border-light` | `#E5E5EA` | `#2C2C2E` |
| `--text-main` | `#1C1C1E` | `#F2F2F7` |
| `--text-muted` | `#8E8E93` | `#8E8E93` |
| `--text-faint` | `#AEAEB2` | `#636366` |

- Cards: sin borde 2px ink; radio 16–18px; sombra día suave `0 1px 3px rgba(0,0,0,.08)`.
- Tipografía: stack sistema; pesos 400–600 (evitar 800); menos uppercase/letter-spacing.
- Separadores/hairlines con `--border-light` / `--border-ink` suavizados.
- City picker / settings: mismos paneles, tokens iOS + hairlines.
- Atenuación solar / night: intactas; tokens night alineados a iOS dark.

## Fuera de alcance

Layout, reloj tipográfico nuevo, otras ramas, glass/blur, cambios de lógica JS/datos.

## Verificación

1. Preview WebView/Chrome ~720×1280 o APK en Redmi.
2. Comprobar día/noche, cards, city picker y settings.
3. Confirmar que el reloj SVG y la atenuación siguen funcionando.
