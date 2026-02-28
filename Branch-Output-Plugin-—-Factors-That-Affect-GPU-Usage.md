# Branch Output Plugin — Factors That Affect GPU Usage

This document explains the elements within the **Branch Output** plugin for OBS Studio that may increase GPU usage, **aside from hardware-accelerated encoding** (e.g., NVENC, QSV, AMF).

---

## Overview

Branch Output works by creating an **independent video pipeline** for each filter instance. This means OBS must perform additional rendering work on the GPU beyond what it normally does for the main output. The more Branch Output filters you use, the greater the GPU load.

The GPU cost varies significantly depending on the **input mode** you select:

- **Independent mix mode** — The independent mix (pipeline) re-renders the full source tree each frame (heavier).
- **Filter input mode** (optimized) — The source tree is rendered only once into a cached texture, which is reused by both the main output and the Branch Output pipeline (more efficient).

---

## 1. Additional Video Pipeline per Filter — Independent Mix Mode (Impact: Very High)

**In Independent mix mode, this is the single largest factor affecting GPU usage.**

Each Branch Output filter creates its own **independent video pipeline (mix)** inside OBS. In **Independent mix mode**, this pipeline must render the source (or scene) **every single frame**, completely separate from the main OBS output.

- If you add a Branch Output filter to a complex scene, the entire scene is rendered **twice per frame** — once for the main OBS output and once for the Branch Output pipeline.
- If you add Branch Output filters to **multiple sources or scenes**, the GPU workload increases proportionally. For example, 4 filters = 4 additional full render passes per frame on top of the main output.

**How to reduce this impact:**

- **Use Filter input mode** instead of Independent mix mode — the optimized Filter input mode avoids re-rendering the full source tree in the pipeline (see Section 2).
- Minimize the number of Branch Output filters running simultaneously.
- Apply filters to simpler sources rather than complex scenes when possible.

---

## 2. Filter Input Mode — Optimized Texture Reuse (Impact: Very Low)

**Filter input mode has been optimized to significantly reduce GPU overhead.** In most cases it is **more efficient** than Independent mix mode, especially for complex sources or scenes.

### How it works

In Filter input mode, the plugin captures the video at the filter's position in the filter chain into a **cached GPU texture**. This texture is then reused for both purposes:

1. **Main output passthrough** — The cached texture is drawn directly to the main output. This is a lightweight texture draw operation that replaces the standard filter passthrough.
2. **Branch Output pipeline** — The independent video pipeline reads the same cached texture, also a lightweight operation.

As a result, the **source tree is rendered only once per frame** (during the capture step), and subsequent uses are cheap texture draws.

### Comparison with Independent mix mode

| Aspect | Independent Mix Mode | Filter Input Mode (Optimized) |
|--------|-------------------|-------------------------------|
| Source tree renders per frame | **2×** (main output + pipeline) | **1×** (capture only) |
| Pipeline render cost | Full source tree rendering (heavy) | Texture draw (very lightweight) |
| Main output passthrough | Standard filter passthrough | Texture draw (very lightweight) |
| Best for | Simple sources with few filters | Complex scenes, sources with many filters |

### When filter input mode is less optimal

- If the source is extremely simple (e.g., a single image or color source), the overhead of the texture capture and draw may be comparable to or slightly more than a direct re-render.

> **💡 TIP**: Filter input mode captures the video at the **filter's position** in the filter chain. If you want to capture the **final output with all effect filters applied** — similar to what Independent mix mode captures — place the Branch Output filter at the **bottom (last)** of the filter list. This ensures the capture occurs after all other filter processing is complete.

### Tradeoffs of Filter input mode

Because Filter input mode captures the video into an intermediate texture before redrawing it, there are several limitations to be aware of:

| Item | Description |
|------|-------------|
| **HDR / 10-bit not supported** | The intermediate texture is created with 8-bit color depth, so HDR and 10-bit color information is not preserved. Use Independent mix mode when working with HDR content. |
| **Alpha blending differences** | The way semi-transparent areas are composited (alpha blending) may differ slightly between the capture into the intermediate texture and the redraw to the main output. This can potentially affect sources that make heavy use of transparency, but is rarely noticeable in normal use. |
| **Color precision rounding** | Minor rounding errors may occur during color space (sRGB) linearization when converting from the internal rendering to the intermediate texture. This is imperceptible in SDR environments. |

> **Summary**: Filter input mode provides commercially acceptable quality for normal SDR usage. If you are working with HDR content, or if color accuracy is especially critical, consider using Independent mix mode instead.

### Fallback behavior

If the texture capture fails (e.g., during resolution changes or when the source is unavailable), the plugin automatically falls back to the standard filter passthrough to ensure the main output is never disrupted.

---

## 3. Resolution Scaling (Impact: Moderate)

If the Branch Output filter's output resolution differs from the source's native resolution (e.g., outputting at half resolution or a custom size), OBS must perform **scaling (resizing)** on the GPU every frame.

The GPU cost of scaling depends on the **scaling method** selected:

| Scaling Method | GPU Cost | Quality |
|---------------|----------|---------|
| Bilinear | Low | Basic |
| Area | Low–Moderate | Good for downscaling |
| Bicubic | Moderate | Good |
| Lanczos | Higher | Best |

**How to reduce this impact:**

- Match the output resolution to the source resolution when possible.
- Use **Bilinear** or **Area** scaling instead of **Lanczos** if GPU usage is a concern.

---

## 4. Color Format Conversion (Impact: Moderate)

When OBS passes rendered frames to the encoder, it may need to **convert the color format** on the GPU (for example, from the internal rendering format to the format required by the encoder). This conversion happens automatically and is performed every frame for each Branch Output pipeline.

This is an inherent cost of having an additional video pipeline and cannot be directly configured.

---

## 5. Blank Screen Rendering When Source Is Hidden (Impact: Very Low)

When the source attached to a Branch Output filter becomes hidden or inactive, the plugin switches to rendering a **solid black frame** instead. This is an extremely lightweight GPU operation and has negligible impact.

---

## 6. Keeping Sources Active (Impact: Low, Indirect)

While a Branch Output filter is running, the plugin keeps its parent source in an **active state**, even if that source is not currently visible on the main OBS output. This means the source continues to decode and prepare video frames, which can indirectly contribute to GPU usage (e.g., a media source continues decoding video).

---

## Summary Table

| Factor | When It Applies | Per-Frame? | Impact |
|--------|----------------|------------|--------|
| Full source tree re-render in pipeline | Independent mix mode only | Yes | **Very High** |
| Texture capture + reuse (Filter input) | Filter input mode only | Yes | **Very Low** |
| Resolution scaling | When output resolution ≠ source resolution | Yes | **Moderate** |
| Color format conversion | Always (while output is active) | Yes | **Moderate** |
| Blank screen rendering | When source is hidden | Yes | **Very Low** |
| Keeping sources active | Always (while output is active) | Indirect | **Low** |

---

## Recommendations for Reducing GPU Usage

1. **Use Filter input mode** — The optimized Filter input mode renders the source tree only once and reuses the cached texture, making it significantly more efficient than Independent mix mode for complex sources.
2. **Use fewer Branch Output filters** — Each filter adds one video pipeline.
3. **Avoid high-cost scaling** — Use Bilinear or Area scaling instead of Lanczos, or match resolutions.
4. **Apply filters to simple sources** — A single camera or media source is far cheaper to re-render than a complex scene with many layers (this matters most in Independent mix mode).
5. **Stop outputs when not needed** — Inactive (disabled) Branch Output filters do not consume GPU resources.
