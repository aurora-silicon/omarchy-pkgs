# Hyprland software-rendering backport

Automatic upstream version bumps are held (`sync: false`) while the packaged release carries [Hyprland #16343](https://github.com/hyprwm/Hyprland/pull/16343) as `software-renderer.patch`. `prepare()` applies that patch with `--fuzz=0`. Hyprland's `release_ring: fast` builds edge, rc, and stable from this recipe. Aquamarine changes in the official/ALARM repositories are checked by the separate six-hour `sync-rebuilds` job through `rebuild_on`, which proposes a package release bump for rebuilding.

The hold does not require staying on v0.56.2 until #16343 lands. If a newer upstream release does not yet include the fix, update `pkgver`, rebase the patch and refresh its checksum, and test software rendering and accelerated rendering before publishing. Keep `sync: false` while the backport is needed.

Remove `sync: false` and `software-renderer.patch` in the same change once the selected upstream release includes the #16343 behavior. Set `pkgver` to that release, then test software rendering and accelerated rendering before publishing.

## Alpha-only scanout planes

`alpha-format-fallback.patch` is Axxzy's fix from [omacom/omarchy-pkgs#3854](https://github.com/omacom/omarchy-pkgs/pull/3854#issuecomment-7308842286), ported to v0.56.2 with its logic unchanged. It lets Hyprland start on scanout planes that offer ARGB/ABGR but no XRGB8888/XRGB2101010, such as Apple DCP on macOS 27 firmware (T6041, T8142). It needs no aquamarine patch. When the plane offers XRGB, or the output reports no formats, behaviour is unchanged. It is not upstream (Hyprland only takes contributions from vouched contributors). When bumping `pkgver`, switch to the v0.57.2 form (`formatToString` moved to `src/ipc/s1/Commands.cpp`), and drop it once a release handles alpha-only planes.

## Scaled and subsurface direct scanout

`scaled-direct-scanout.patch` enables direct scanout via `Aquamarine::COutputState::setBufferView()` for scaled, cropped, pillarboxed, and letterboxed fullscreen windows (including Wine-Wayland Vulkan subsurfaces over a blank/black parent surface and surfaces declaring opacity via `wl_surface.set_opaque_region`), delivers monitor `SCANOUT` dmabuf feedback tranches to fullscreen subsurfaces on frame 0 and across format-table resets, pre-checks plane format/modifier support and destroyed dmabufs before mutating output state, clears pillarbox/letterbox margins to solid black on composed solitary fallback frames, and reports `ZERO_COPY` presentation feedback for scanned-out subsurfaces. It modifies no existing public Hyprland headers so plugin ABI is unchanged.

Requires `aquamarine >= 0.15.1-1.2` (`COutputState::setBufferView()`, [aurora-silicon/omarchy-pkgs#19](https://github.com/aurora-silicon/omarchy-pkgs/pull/19)), which must be published to `edge` before building/publishing this package. Drop once upstream Hyprland supports scaled/positioned direct scanout and subsurface scanout-tranche delivery.
