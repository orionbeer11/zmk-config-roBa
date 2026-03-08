# Auto Mouse Layer (Input Processor) Implementation Notes

## Applied changes

- `boards/shields/roBa/roBa_R.overlay`
  - Added `#include <input/processors.dtsi>`.
  - Added `input-processors = <&zip_temp_layer 4 10000>;` to `trackball_listener`.
  - Added `&zip_temp_layer` settings:
    - `require-prior-idle-ms = <200>;`
    - `excluded-positions = <18 19 20>;`
- `config/roBa.keymap`
  - Removed `automouse-layer = <4>;` from `&trackball` (Input Processor now controls layer switching).
  - Kept `scroll-layers = <5>;`.
  - Changed center thumb key from `&lt_to_layer_0 6 INT_HENKAN` to `&mo 6`.
- `boards/shields/roBa/roBa_R.conf`
  - Set `CONFIG_PMW3610_AUTOMOUSE_TIMEOUT_MS=0` to avoid dual automouse control.

## Excluded positions used

`excluded-positions = <18 19 20>;`

These are the three mouse button keys in `MOUSE` layer row 2 right hand side:

- `18`: `&mkp MB1`
- `19`: `&mkp MB3`
- `20`: `&mkp MB2`

## How to re-calculate key positions

Position numbering follows keymap binding order from top-left to bottom-right:

- Row 1: positions `0..9`
- Row 2: positions `10..21`
- Row 3: positions `22..33`
- Row 4: positions `34..42`

For each row, count bindings left-to-right exactly as written in the `bindings = < ... >` block.

## Optional extension (mouse click extends timeout)

If your ZMK version exposes `&mkp_input_listener`, you can add this to `roBa_R.overlay`:

```dts
&mkp_input_listener {
    input-processors = <&zip_temp_layer 4 10000>;
};
```

## Build and UF2 retrieval (GitHub Actions)

1. Push branch to your fork.
2. Open the Actions run (`build.yaml` matrix).
3. Download artifacts:
   - `roBa_R` UF2
   - `roBa_L` UF2
   - optional `settings_reset` UF2
4. Flash each side with the matching UF2.
