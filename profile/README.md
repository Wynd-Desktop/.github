<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg" />
  <img alt="Wynd — Pure-Rust Wayland desktop environment for Linux" src="./banner-dark.svg" width="100%" />
</picture>

<br/>

**Wynd** is a floating Wayland desktop environment for Linux built around a calm, predictable **Fluent 2** visual language (Dark Mica and Light Mica), a pure-Rust stack (`unsafe_code = "forbid"` target), and an end-to-end **Vulkan** graphics pipeline.

### Architecture

| Layer | Stack | Role |
| :--- | :--- | :--- |
| **Compositor & WM** | `Smithay`, `calloop`, `drm` | Pure-Rust Wayland compositor and floating window manager (no `libwayland-server`, `libdrm`, or `libgbm`) |
| **Renderer** | `wynd-vk` (`wgpu` Vulkan + `wgpu-dmabuf`) | Safe Vulkan pipeline, WGSL shaders (Mica, Acrylic, SDF), zero-copy DMA-BUF with explicit `sync_file` fences |
| **Shell UI** | `zed-industries/gpui` (`gpui_renderer_wgpu`) | GPU-accelerated shell surfaces, `Taffy` layout, `AccessKit`, and `layer_shell` |
| **Lock Screen & Bus** | `wynd-lock` (`tiny-skia`, `cosmic-text`), `zbus` | Software lockscreen renderer, pure-Rust D-Bus integration, and live-reload TOML configuration |

### Repositories

- **[`Wynd-Desktop/wynd`](https://github.com/Wynd-Desktop/wynd)** — core workspace (`wynd-comp`, `wynd-vk`, `wynd-shell`, `wynd-lock`, `wynd-ipc`, `wynd-sys`, `wynd-theme`, `wynd-ctl`).

### License

Dual-licensed under **MIT OR Apache-2.0**. Independent open-source project; not affiliated with Microsoft.
