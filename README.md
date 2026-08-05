# percyus_displays

Shared display stack for Percyus hardware projects.

---

## Layout

```
percyus_displays/
├── st7789/     # panel-specific: ST7789 driver + SPI bus seam (C)
├── gfx/        # broad: canvas, framebuffer, colors, bitmap loader, font (C++)
├── screen/     # broad: Screen interface + generic ScreenManager (C++)
├── input/      # broad: debounced button logic, no GPIO dependency (C++)
├── storage/    # broad: byte-reader seam for loading assets (C)
├── test/       # host tests + mocks (Unity)
├── Makefile    # host test runner
└── library.json
```

Only `st7789/` is tied to a specific panel. Everything else is panel-agnostic —
a second driver (ILI9341, ST7796) becomes a sibling folder, not a rewrite.

## Layering

Strict, and worth preserving:

- The **C driver** (`st7789/`) knows nothing about graphics.
- The **C++ canvas** (`gfx/`) knows nothing about the driver, except
  `FramebufferCanvas::flush()` — the single seam where pixels reach hardware.
- The abstract `Canvas` has zero driver dependency, so it is fully host-testable.
- The hardware seam is a function-pointer ops table (`spi_bus_ops_t`), which is
  what lets a mock stand in for real SPI in the tests.

Errors differ by layer on purpose: the driver **errors** on out-of-range input
(an off-panel address window is a bug), while graphics primitives **clip
silently** (a sprite sliding off-screen is normal).

## Tests

```bash
make test     # builds and runs all four suites; vendors Unity on first run
make clean
```

Four suites, all host-based — no hardware required:

| Suite | Covers |
|---|---|
| driver | ST7789 command/byte streams against a mock SPI bus |
| canvas | Canvas primitives, framebuffer, clipping, flush scaling |
| screen | `ScreenManager` registry and debounced `Buttons`, against local stubs |
| bitmap | Storage reader seam, RGB565 bitmap loading, font rendering |

Unity is vendored on demand into `test/vendor/` and is gitignored, never
committed.

## Use from PlatformIO

```ini
lib_deps = https://github.com/okeith12/percyus_displays.git
```

Headers resolve by basename (`st7789.h`, `canvas.hpp`, `screen_manager.hpp`,
`buttons.hpp`, `storage.h`).

## What deliberately lives elsewhere

Application content stays in the consuming project — sprite assets, concrete
screens, and the `screen_id` enum that names an app's screens. `ScreenManager`
is templated on that enum, so each app declares its own without touching the
package.
