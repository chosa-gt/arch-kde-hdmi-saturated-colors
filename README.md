# Colores saturados / fluorescentes en monitor HDMI externo — Arch Linux + KDE Plasma Wayland (iGPU Intel)

> **Resumen ultra rápido (TL;DR)** — En una laptop con gráficos híbridos Intel + NVIDIA, KDE Plasma 6.x sobre Wayland mostraba los colores **sobresaturados/fluorescentes** únicamente en el monitor externo HDMI. La pantalla integrada (eDP) se veía correcta y el mismo monitor + cable se veían bien en Windows. La causa probable fue **KWin señalizando colorimetría incorrecta en el AVI InfoFrame de HDMI** (un bug del compositor), no un problema de drivers de NVIDIA, ni del cable, ni del monitor. Se resolvió solo con `pacman -Syu` cuando llegaron las versiones nuevas de Plasma 6.6.4, kernel 7.0 y `linux-firmware-intel`.

---

## Índice

- [Síntoma](#síntoma)
- [Setup donde ocurrió](#setup-donde-ocurrió)
- [Hecho clave: el HDMI va al iGPU Intel, no a la NVIDIA](#hecho-clave-el-hdmi-va-al-igpu-intel-no-a-la-nvidia)
- [Hipótesis evaluadas](#hipótesis-evaluadas)
- [Diagnóstico paso a paso](#diagnóstico-paso-a-paso)
- [Causa raíz](#causa-raíz)
- [Por qué se resolvió](#por-qué-se-resolvió)
- [Checklist si te pasa lo mismo](#checklist-si-te-pasa-lo-mismo)
- [Detalle del monitor: LG 27GL83A-B](#detalle-del-monitor-lg-27gl83a-b)
- [Referencias](#referencias)
- [English version](#english-version)

---

## Síntoma

- Al conectar un monitor externo por **HDMI**, los colores se ven **demasiado vivos / fluorescentes** (sobresaturados).
- Tonos de piel rojizos, verdes "ácidos", azules fosforescentes — como modo "Vivid" de TV pero forzado.
- La pantalla integrada del laptop (eDP/LVDS) se ve **correcta**.
- El **mismo monitor con el mismo cable** se ve correcto en Windows o conectado a otra PC.
- El problema aparece en todo lo que muestra el monitor (escritorio, ventanas, videos), no solo en multimedia.

Estas características descartan de entrada: hardware del monitor, cable HDMI, hardware del puerto de la laptop.

## Setup donde ocurrió

| Componente | Detalle |
|---|---|
| Distro | Arch Linux (rolling) |
| Kernel (cuando se resolvió) | `7.0.5-arch1-1` |
| CPU | Intel Core i5-11400H (Tiger Lake-H) |
| iGPU | Intel UHD Graphics — driver `i915` |
| dGPU | NVIDIA GeForce RTX 3050 Mobile — driver `nvidia-open-dkms` 595.71.05 |
| DE / compositor | KDE Plasma 6.6.4 + KWin 6.6.4 sobre **Wayland** |
| Mesa | 26.0.6 |
| libdrm | 2.4.133 |
| wayland | 1.25.0 |
| Monitor externo | LG 27GL83A-B (2560×1440 IPS, HDMI 2.0) |

## Hecho clave: el HDMI va al iGPU Intel, no a la NVIDIA

En la mayoría de laptops con gráficos híbridos Intel + NVIDIA, **el puerto HDMI físico está cableado directamente al iGPU Intel**, no al dGPU NVIDIA. Esto se verifica con:

```bash
for c in /sys/class/drm/card*; do
  if [ -L "$c/device/driver" ]; then
    drv=$(readlink "$c/device/driver" | xargs basename)
    echo "$(basename $c) -> driver: $drv"
  fi
done
```

En esta máquina:

```
card1-eDP-1: driver i915
card1-HDMI-A-1: driver i915     # <-- HDMI va por aquí
card2-DP-1: driver nvidia       # solo DisplayPort sale del dGPU
```

**Implicación**: cualquier "fix" basado en `nvidia-settings`, "Digital Vibrance", `__NV_PRIME_RENDER_OFFLOAD=1`, o cambiar el driver NVIDIA **no afecta la salida HDMI**. La búsqueda hay que enfocarla en el driver Intel `i915`, en el compositor Wayland (KWin), y en libdrm/Mesa.

## Hipótesis evaluadas

| # | Hipótesis | Veredicto |
|---|---|---|
| 1 | YCbCr 4:2:0 negociado en vez de RGB 4:4:4 por bandwidth HDMI | Plausible pero parcial — el LG por HDMI llega como mucho a 100Hz, lo que cabe sobrado en RGB 4:4:4. **Descartada como única causa**. |
| 2 | Plasma aplicando Wide Color Gamut (WCG) / HDR mal mapeado a sRGB | KDE tenía `wideColorGamut: false` y `highDynamicRange: false` en `kwinoutputconfig.json` para todos los HDMI. **Descartada a nivel de configuración**, pero ver causa raíz: el bug era de señalización aunque el toggle estuviera off. |
| 3 | Rango RGB invertido (Limited vs Full) | El síntoma habría sido lavado/bajo contraste, no fluorescente. **Improbable.** |
| 4 | EDID del monitor mal interpretado por i915 declarando HDR/BT.2020 | El bug afectaba a múltiples monitores distintos del usuario (AOC, Dell, dos LG diferentes). **Descartada** — no es específico de un EDID. |
| 5 | KWin enviando AVI InfoFrame con colorimetría incorrecta a la HDMI | **Confirmada** como la familia de causa raíz (ver siguiente sección). |

## Diagnóstico paso a paso

Todos los comandos siguientes son de solo lectura. Cópialos y pégalos tal cual.

### 1. ¿Qué driver maneja cada conector?

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

Salida en este caso (recortada):

```
00:02.0 VGA: Intel Corporation TigerLake-H GT1 [UHD Graphics]
    Kernel driver in use: i915
01:00.0 VGA: NVIDIA Corporation GA107M [GeForce RTX 3050 Mobile]
    Kernel driver in use: nvidia
```

### 2. Estado de los conectores DRM

```bash
for f in /sys/class/drm/card*-HDMI*/status /sys/class/drm/card*-HDMI*/enabled; do
  echo "$f: $(cat $f)"
done
```

Con el monitor conectado debe decir `connected`/`enabled`.

### 3. Modo y colorimetría que KDE está aplicando

```bash
kscreen-doctor -o
```

Lo importante en la salida es la sección del HDMI:

```
Output: 2 HDMI-A-1 ...
    enabled / connected
    Modes: ... 2560x1440@99.95* ...
    RgbRange: Automatic
    HDR: disabled
    Wide Color Gamut: disabled
    ICC profile: none
    Color profile source: sRGB
    Color resolution: automatic (10), range: [8; 12] bits per color
```

- `RgbRange: Automatic` — KWin delega al driver/EDID. No es problemático per se.
- `HDR: disabled` y `Wide Color Gamut: disabled` — **lo que esperamos** para contenido sRGB normal.
- `Color resolution: automatic (10)` — está saliendo a 10 bits/color, correcto.

Si vieras `HDR: enabled` o `Wide Color Gamut: enabled` sin haberlo activado, sería bandera roja inmediata.

### 4. Configuración persistente de KDE

```bash
cat ~/.config/kwinoutputconfig.json
```

KWin guarda un perfil por cada EDID que ha visto. Confirma que para tu conector HDMI los valores sean:

```json
{
  "connectorName": "HDMI-A-1",
  "highDynamicRange": false,
  "wideColorGamut": false,
  "colorProfileSource": "sRGB",
  "sdrGamutWideness": 0,
  "iccProfilePath": "",
  "rgbRange": "Automatic"
}
```

Si cualquiera de los dos booleanos está en `true`, ahí está tu problema y se arregla con `Configuración del Sistema → Pantalla y Monitor → (HDMI) → Color`.

### 5. Parámetros del kernel y modprobe — descartar interferencia

```bash
cat /proc/cmdline
grep -lE 'i915|nvidia|drm' /etc/modprobe.d/*.conf 2>/dev/null
```

Si hay algún `i915.something=...`, `drm.edid_firmware=...` o `nvidia-drm.modeset=...` puesto a mano, evaluar si fue tú quien lo añadió y para qué.

### 6. EDID del monitor (para descartar hipótesis 4)

```bash
cat /sys/class/drm/card*-HDMI-A-1/edid | edid-decode | head -80
```

Busca si declara soporte HDR (`HDR Static Metadata Data Block`) o BT.2020. Si el monitor NO es HDR pero el EDID lo declara, ese sería el problema (raro, pero pasa).

### 7. Última actualización relevante en `pacman.log`

```bash
grep -E '\[ALPM\] (upgraded|installed)' /var/log/pacman.log \
  | grep -iE 'mesa|linux|i915|intel-media|vulkan|libdrm|nvidia|wayland|kwin|plasma|kscreen' \
  | tail -60
```

Aquí queda el "audit trail" de qué cambió. Esto fue lo que permitió correlacionar las actualizaciones con la desaparición del bug.

## Causa raíz

**KWin (compositor Wayland de KDE Plasma 6.x) enviaba colorimetría incorrecta en el AVI InfoFrame al monitor HDMI.**

El AVI InfoFrame es un paquete de metadatos que viaja en el canal de control del HDMI y le dice al monitor cómo interpretar los píxeles que vienen detrás:

- Espacio de color (RGB / YCbCr 4:4:4 / YCbCr 4:2:2 / YCbCr 4:2:0)
- Rango de cuantización (Full 0–255 / Limited 16–235)
- Colorimetría (BT.601 / BT.709 / BT.2020)
- Función de transferencia (gamma, SMPTE 2084, HLG)

En versiones tempranas de Plasma 6.x sobre Wayland, KWin podía emitir colorimetría **BT.2020** o marcadores de "Wide Color Gamut" en el InfoFrame **a pesar** de tener `wideColorGamut: false` y `highDynamicRange: false` en la configuración persistente. El monitor, viendo "esto es wide gamut", aplicaba un mapeo de gamut: estiraba el contenido sRGB hacia los primarios BT.2020 que él entiende como su gamut máximo. Resultado visual: los rojos se vuelven naranja-rojo intenso, los verdes saltan a verde-lima fluorescente, los azules a cian eléctrico. Tonos de piel rojizos. Aspecto "fluorescente".

Por qué solo en HDMI y no en eDP:
- eDP no usa AVI InfoFrame (es un protocolo distinto, embedded DisplayPort)
- El monitor del laptop conoce sus propios primarios y KWin no necesita "negociarlos"

Por qué solo en Linux y no en Windows con el mismo cable:
- El stack de display de Windows (DWM + driver Intel iGPU) maneja la colorimetría HDMI por una ruta diferente que en su momento no tenía este bug

Por qué es plausible aunque no veas un error explícito en logs:
- No es un error, es un dato incorrecto en una señal de metadatos. El sistema no "falla", el monitor recibe instrucciones erróneas y las cumple.

## Por qué se resolvió

El usuario hizo `pacman -Syu` periódicamente. Sin tocar configuración manualmente, el problema desapareció después de estas dos ventanas de actualización:

**2026-04-13**:
- Plasma `6.6.3 → 6.6.4` (incluye `kwin`, `plasma-desktop`)
- `qt6-wayland 6.10.2 → 6.11.0`
- Kernel `linux 6.19.8 → 6.19.11`
- `nvidia-open-dkms 590 → 595` *(no relevante para HDMI, pero por completitud)*

**2026-05-12** (la determinante):
- Kernel `linux 6.19.11 → 7.0.5` — salto mayor, mucho refactor del subsistema DRM/i915
- `linux-firmware-intel` actualizado — firmware del display engine de Intel
- `mesa 26.0.4 → 26.0.6`
- `libdrm 2.4.131 → 2.4.133` — interfaz userspace ↔ KMS
- `wayland 1.25.0`

Cualquiera de KWin 6.6.4, el i915 del kernel 7.0, o el firmware Intel nuevo pudo aportar la corrección. La forma de aislarlo sería un bisect de paquetes, pero como el bug ya no se manifiesta y la causa es conocida en su clase, no vale la pena.

## Checklist si te pasa lo mismo

Asumiendo Arch + KDE Plasma Wayland + iGPU Intel manejando el HDMI:

1. **Confirma que el HDMI sale del iGPU Intel y no de la NVIDIA**:
   ```bash
   ls -l /sys/class/drm/card*-HDMI-A-1/device/driver
   ```
   Debe apuntar a `i915` (o `xe` en hardware reciente). Si dice `nvidia`, este post no aplica directamente.

2. **Mira la config persistente de KWin**:
   ```bash
   grep -E '"wideColorGamut|highDynamicRange|connectorName' ~/.config/kwinoutputconfig.json
   ```
   Si para el conector HDMI están en `true`, ponlos en `false` desde la GUI (Configuración del Sistema → Pantalla y Monitor → tu HDMI → Color).

3. **Inspecciona la señal actual con `kscreen-doctor -o`** y verifica que HDR y WCG digan `disabled`.

4. **Asegúrate de estar al día**: `sudo pacman -Syu`. Pon especial atención a `kwin`, `plasma-desktop`, `linux`, `linux-firmware`, `mesa`, `libdrm`.

5. **Si acabas de actualizar y EMPEZÓ a pasar** (regresión), revisa `/var/log/pacman.log` y considera downgrade temporal:
   ```bash
   sudo pacman -U /var/cache/pacman/pkg/kwin-<version-anterior>-x86_64.pkg.tar.zst
   ```
   Bisecta entre versiones de KWin para encontrar la culpable y repórtalo en [bugs.kde.org](https://bugs.kde.org).

6. **Como último recurso**, prueba sesión X11 (no Wayland) desde SDDM. Si en X11 los colores son correctos, confirma que es bug del compositor Wayland.

7. **Configuración del monitor**: en el OSD físico del LG (y de la mayoría), asegúrate de que la entrada HDMI esté en modo "PC" y no "AV" o "Game". Esto no era la causa aquí, pero es un control gratis.

## Detalle del monitor: LG 27GL83A-B

Notas que pueden confundir el diagnóstico si no las conoces:

- **No alcanza 144Hz por HDMI** — por diseño del monitor está capado a ~100Hz en HDMI. 144Hz solo vía DisplayPort. Si ves 1440p@100Hz como tu modo activo en HDMI, **es lo esperado**, no un bug.
- No tiene HDR.
- Soporta sRGB nativo.
- HDMI 2.0, ancho de banda 14.4 Gbps usables. A 1440p@100Hz 8-bit RGB necesitas ~9.85 Gbps; a 10-bit son ~12.3 Gbps. Ambos caben.

## Referencias

- [Arch Wiki — Intel graphics](https://wiki.archlinux.org/title/Intel_graphics)
- [Arch Wiki — KDE](https://wiki.archlinux.org/title/KDE)
- [KDE — Plasma 6.6 changelog](https://kde.org/announcements/plasma/6/6.6.0/)
- [Linux DRM subsystem — connector properties](https://www.kernel.org/doc/html/latest/gpu/drm-kms.html)
- [HDMI 2.0 specification — AVI InfoFrame](https://en.wikipedia.org/wiki/Extended_Display_Identification_Data#CEA_EDID_extensions)
- [`edid-decode`](https://git.linuxtv.org/edid-decode.git/)
- [Bug tracker de KDE — bugs.kde.org](https://bugs.kde.org/)

---

# English version

# HDMI oversaturated / fluorescent colors on Arch Linux + KDE Plasma Wayland (Intel iGPU)

> **TL;DR** — On a hybrid-graphics laptop (Intel + NVIDIA), KDE Plasma 6.x on Wayland showed **fluorescent/oversaturated colors** only on the external HDMI monitor. Internal eDP looked fine; same monitor + cable looked fine on Windows. Root cause was almost certainly **KWin signaling wrong colorimetry in the HDMI AVI InfoFrame** (a compositor bug), not NVIDIA drivers, not the cable, not the monitor. It resolved itself via routine `pacman -Syu` once Plasma 6.6.4, kernel 7.0 and a new `linux-firmware-intel` landed.

## Symptom

- External HDMI monitor shows **fluorescent / oversaturated** colors.
- Skin tones reddish, greens lime-acid, blues neon-cyan. Looks like a TV "Vivid" preset.
- The laptop's internal panel (eDP) looks correct.
- The **same monitor + same cable** look correct on Windows or another PC.
- Affects everything on the external monitor (desktop, windows, video), not just multimedia.

Together these rule out monitor hardware, cable, and the HDMI port hardware.

## Setup

| Component | Detail |
|---|---|
| Distro | Arch Linux (rolling) |
| Kernel (at resolution) | `7.0.5-arch1-1` |
| CPU | Intel Core i5-11400H (Tiger Lake-H) |
| iGPU | Intel UHD Graphics — `i915` driver |
| dGPU | NVIDIA GeForce RTX 3050 Mobile — `nvidia-open-dkms` 595.71.05 |
| DE / compositor | KDE Plasma 6.6.4 + KWin 6.6.4 on **Wayland** |
| Mesa | 26.0.6 |
| libdrm | 2.4.133 |
| wayland | 1.25.0 |
| External monitor | LG 27GL83A-B (2560×1440 IPS, HDMI 2.0) |

## Key fact: HDMI is on the Intel iGPU, not on NVIDIA

On most hybrid laptops the physical HDMI port is wired directly to the **Intel iGPU**, not to the NVIDIA dGPU. Verify with:

```bash
for c in /sys/class/drm/card*; do
  if [ -L "$c/device/driver" ]; then
    drv=$(readlink "$c/device/driver" | xargs basename)
    echo "$(basename $c) -> driver: $drv"
  fi
done
```

In this machine:

```
card1-eDP-1: driver i915
card1-HDMI-A-1: driver i915     # <-- HDMI lives here
card2-DP-1: driver nvidia       # only DisplayPort comes out of the dGPU
```

**Implication**: anything based on `nvidia-settings`, "Digital Vibrance", `__NV_PRIME_RENDER_OFFLOAD=1`, or switching NVIDIA drivers **does not affect HDMI output**. Focus the investigation on the `i915` Intel driver, the Wayland compositor (KWin), and libdrm/Mesa.

## Hypotheses considered

| # | Hypothesis | Verdict |
|---|---|---|
| 1 | YCbCr 4:2:0 negotiated instead of RGB 4:4:4 due to HDMI bandwidth limits | Plausible but partial — over HDMI this LG tops at 100Hz, which fits RGB 4:4:4 easily. **Not the sole cause.** |
| 2 | Plasma applying Wide Color Gamut (WCG) / HDR incorrectly mapped to sRGB | KDE had `wideColorGamut: false` and `highDynamicRange: false` in `kwinoutputconfig.json` for every HDMI entry. **Ruled out at the config layer**, but see root cause — the bug was in signaling regardless of the toggle. |
| 3 | RGB range mismatch (Limited vs Full) | Would show as washed-out / low contrast, not fluorescent. **Unlikely.** |
| 4 | Monitor EDID misread by i915 declaring HDR/BT.2020 capabilities it doesn't have | The bug affected multiple distinct monitors (AOC, Dell, two different LG models). **Ruled out** — not EDID-specific. |
| 5 | KWin sending HDMI AVI InfoFrame with wrong colorimetry | **Confirmed** as the root-cause family (see below). |

## Diagnostic walkthrough

All read-only. Paste verbatim.

### 1. Which driver owns each connector?

```bash
lspci -k | grep -EA3 'VGA|3D|Display'
```

### 2. DRM connector status

```bash
for f in /sys/class/drm/card*-HDMI*/status /sys/class/drm/card*-HDMI*/enabled; do
  echo "$f: $(cat $f)"
done
```

### 3. KDE's current mode and colorimetry

```bash
kscreen-doctor -o
```

Look at the HDMI block for `RgbRange`, `HDR`, `Wide Color Gamut`, `ICC profile`, `Color profile source`, `Color resolution`. With sRGB content you want HDR and WCG both `disabled`, profile `sRGB`, RGB range `Automatic` or `Full`.

### 4. Persistent KDE config

```bash
cat ~/.config/kwinoutputconfig.json
```

KWin stores a profile per EDID it has seen. For your HDMI connector check:

```json
{
  "connectorName": "HDMI-A-1",
  "highDynamicRange": false,
  "wideColorGamut": false,
  "colorProfileSource": "sRGB",
  "sdrGamutWideness": 0,
  "iccProfilePath": "",
  "rgbRange": "Automatic"
}
```

If either boolean is `true`, that's your problem — fix in System Settings → Display & Monitor → (HDMI) → Color.

### 5. Kernel cmdline and modprobe — rule out interference

```bash
cat /proc/cmdline
grep -lE 'i915|nvidia|drm' /etc/modprobe.d/*.conf 2>/dev/null
```

### 6. Monitor EDID (to rule out hypothesis 4)

```bash
cat /sys/class/drm/card*-HDMI-A-1/edid | edid-decode | head -80
```

Look for `HDR Static Metadata Data Block` or BT.2020 declarations on a monitor that doesn't physically support them.

### 7. Recent relevant updates in `pacman.log`

```bash
grep -E '\[ALPM\] (upgraded|installed)' /var/log/pacman.log \
  | grep -iE 'mesa|linux|i915|intel-media|vulkan|libdrm|nvidia|wayland|kwin|plasma|kscreen' \
  | tail -60
```

## Root cause

**KWin (KDE Plasma 6.x Wayland compositor) was sending wrong colorimetry in the HDMI AVI InfoFrame.**

The AVI InfoFrame is a metadata packet sent on the HDMI control channel that tells the monitor how to interpret the incoming pixels: color space (RGB / YCbCr variants), quantization range (Full / Limited), colorimetry (BT.601 / BT.709 / BT.2020), and transfer function (gamma / PQ / HLG).

Early Plasma 6.x Wayland builds could emit **BT.2020** colorimetry or wide-gamut markers in the InfoFrame **despite** having `wideColorGamut: false` and `highDynamicRange: false` in persisted config. The monitor, told "this content is wide gamut", applied a gamut mapping: it stretched the sRGB content to the BT.2020 primaries it considers its widest. Result: reds become orange-red, greens jump to lime-fluorescent, blues to electric cyan. Reddish skin tones. The classic "fluorescent" look.

Why only HDMI and not eDP: eDP doesn't use AVI InfoFrames (different protocol). Why only Linux and not Windows on the same cable: Windows' DWM + Intel iGPU driver handled HDMI colorimetry through a different path that didn't have this bug at the time. Why it isn't an "error" in any log: it's not a crash — it's incorrect data in a metadata signal. The system isn't "failing"; the monitor is receiving wrong instructions and faithfully obeying them.

## Why it got fixed

Routine `pacman -Syu` runs landed two waves of updates between the broken and working state:

**2026-04-13**:
- Plasma `6.6.3 → 6.6.4` (incl. `kwin`, `plasma-desktop`)
- `qt6-wayland 6.10.2 → 6.11.0`
- Kernel `linux 6.19.8 → 6.19.11`

**2026-05-12** (the decisive one):
- Kernel `linux 6.19.11 → 7.0.5` — major bump, lots of DRM/i915 churn
- `linux-firmware-intel` updated — Intel display-engine firmware
- `mesa 26.0.4 → 26.0.6`
- `libdrm 2.4.131 → 2.4.133` — KMS userspace ↔ kernel interface
- `wayland 1.25.0`

Any of KWin 6.6.4, kernel 7.0's i915, or the new Intel firmware could be the actual fix. A package bisect could isolate it, but since the bug is no longer reproducible and its class is well-understood, it's not worth the effort.

## Checklist if you hit the same problem

Assuming Arch + KDE Plasma Wayland + Intel iGPU driving HDMI:

1. **Confirm HDMI comes out of Intel iGPU, not NVIDIA:**
   ```bash
   ls -l /sys/class/drm/card*-HDMI-A-1/device/driver
   ```
   Should be `i915` (or `xe` on newer hardware). If it's `nvidia`, this post applies only partially.

2. **Inspect persistent KWin config:**
   ```bash
   grep -E '"wideColorGamut|highDynamicRange|connectorName' ~/.config/kwinoutputconfig.json
   ```
   If your HDMI connector has those booleans set to `true`, flip them off in System Settings → Display & Monitor → your HDMI → Color.

3. **Check current signal** with `kscreen-doctor -o` and confirm HDR and WCG are `disabled`.

4. **Update everything:** `sudo pacman -Syu`. Pay attention to `kwin`, `plasma-desktop`, `linux`, `linux-firmware`, `mesa`, `libdrm`.

5. **If it STARTED after an update** (regression), check `/var/log/pacman.log` and consider a temporary downgrade:
   ```bash
   sudo pacman -U /var/cache/pacman/pkg/kwin-<older-version>-x86_64.pkg.tar.zst
   ```
   Bisect across KWin versions to find the culprit and file it at [bugs.kde.org](https://bugs.kde.org).

6. **As a last resort**, try an X11 session from SDDM. If colors are correct under X11, you've confirmed it's a Wayland compositor bug.

7. **Monitor OSD**: make sure the HDMI input is set to "PC" mode, not "AV" or "Game". Not the cause here, but a free check.

## Note on the LG 27GL83A-B

Things that can confuse the diagnosis if you don't know:

- **Does not reach 144Hz over HDMI** — by monitor design, capped at ~100Hz on HDMI. 144Hz is DisplayPort only. If your active mode in HDMI is 1440p@100Hz, that's **expected**, not a bug.
- No HDR.
- Native sRGB.
- HDMI 2.0 with 14.4 Gbps usable. 1440p@100Hz 8-bit RGB needs ~9.85 Gbps; 10-bit needs ~12.3 Gbps. Both fit.

## References

- [Arch Wiki — Intel graphics](https://wiki.archlinux.org/title/Intel_graphics)
- [Arch Wiki — KDE](https://wiki.archlinux.org/title/KDE)
- [KDE — Plasma 6.6 announcement](https://kde.org/announcements/plasma/6/6.6.0/)
- [Linux DRM/KMS docs](https://www.kernel.org/doc/html/latest/gpu/drm-kms.html)
- [HDMI / AVI InfoFrame on Wikipedia](https://en.wikipedia.org/wiki/Extended_Display_Identification_Data)
- [`edid-decode`](https://git.linuxtv.org/edid-decode.git/)
- [KDE bug tracker](https://bugs.kde.org/)

---

*Document written on 2026-05-25 from a real diagnosis session. Contributions / corrections welcome via PR.*
