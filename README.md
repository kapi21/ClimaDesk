# ClimaDesk

**Dale una segunda vida a ese móvil o tablet que ya no usas.**

ClimaDesk convierte un Android antiguo en un **dashboard de escritorio**: reloj a pantalla completa, clima, métricas y previsión. Sin cuentas, sin publicidad y sin depender de un PC.

Una sola APK (**v2.0.3**) adaptable a móvil y tablet, con pieles **Original** y **Apple Feel**.

### Galaxy Tab 2 — Color
![ClimaDesk Tablet](docs/tablet-preview.png)

### Redmi 4X — Landscape
![ClimaDesk Redmi](docs/redmi-preview.png)

---

## Descargar

Release: **[v2.0.3](https://github.com/kapi21/ClimaDesk/releases/tag/v2.0.3)**

- APK: [`Climadesk-v2.0.3.apk`](https://github.com/kapi21/ClimaDesk/releases/download/v2.0.3/Climadesk-v2.0.3.apk)
- Mismo `applicationId` (`es.climadesk.app`): al instalar sustituye builds anteriores (Lite/Tab).

Rama de desarrollo actual: `tablet-galaxy-tab2-color-apple`.

---

## ¿Para qué sirve?

- **Reloj de mesa** siempre encendido
- **Clima local** (Open-Meteo) + calidad del aire + previsión 7 días
- **Kiosk** inmersivo (puede ser launcher / Home)
- Autónomo: solo Wi‑Fi (o datos) e internet

Ideal para despacho, cocina, taller o cualquier rincón donde quieras un vistazo rápido.

---

## Características

| | |
|---|---|
| 🕐 | Reloj grande (7 segmentos u tipográfico en Apple Feel) |
| 🌤️ | Clima actual, sensación, horas y 7 días |
| 📍 | GPS / ciudad manual |
| 🎨 | Pieles **Original** y **Apple Feel** (+ tipografía Apple Soft / Inter) |
| 🌓 | Día / noche automático o fijo |
| 📶 | Offline con último parte guardado |
| 📐 | Layout responsive (tablet, móvil landscape densos tipo Redmi) |

---

## Requisitos

- Android **5.0+** (API 21)
- Internet para el clima
- Ubicación opcional (si la deniegas, fija una ciudad)

---

## Uso rápido

1. Instala el APK del [release](https://github.com/kapi21/ClimaDesk/releases/tag/v2.0.3).
2. En **Ajustes** elige piel (Original / Apple Feel) y tipografía si quieres.
3. Déjalo en carga como reloj de mesa.

### Kiosk (launcher)

Desde **v1.8** puede ser Home y arrancar al reiniciar. En MIUI: permitir **Autostart**.

**Activar:** Home → ClimaDesk → Siempre.  
**Quitar:** Ajustes → Apps → ClimaDesk → defaults / Autostart.

### Gestos

- **📍** — auto-ubicación  
- **↻** — refrescar clima  
- **Ciudad** — selector manual  
- **⚙️** — tipografía, piel, día/noche, intervalo  

---

## Compilar

```bat
cd kiosk-app
gradlew.bat assembleDebug
```

APK: `kiosk-app/app/build/outputs/apk/debug/app-debug.apk`

---

## Privacidad

Sin cuentas ni telemetría propia. Open-Meteo para clima; ciudad y caché solo en el dispositivo.

---

## Roadmap

| Estado | Qué |
|--------|-----|
| ✅ | APK universal 2.0.3 (pieles + responsive Redmi/Tab) |
| ✅ | Kiosk Home + autoarranque |
| Opcional | Piel Mono e-ink en la misma APK |
| Luego | `targetSdk` alto / Play Store (si se publica) |

Detalle: [HANDOFF.md](HANDOFF.md).

---

## Licencia

Apache License 2.0 — ver [LICENSE](LICENSE).

---

*Un móvil viejo no tiene por qué acabar en un cajón. Puede ser el mejor reloj de tu escritorio.*
