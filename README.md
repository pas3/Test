# Bashir Electronic — 9.00 route test

Experimental build based on `Bashir_Electronic_2_Updated.zip`.

- PS4 9.00–10.xx and 11.00–11.52: routes the existing Wobkot userland to the bundled legacy Lapse kernel module (`bashir/src/lapse.js`).
- PS4 12.00–14.02: remains on the existing Afterglow module (`bashir/src/ps4/afterglow.js`).
- Restores the original two 4 MiB WebKit spray buffers. The 3 MiB experiment was rolled back because it did not resolve the reported error.
- Does not alter `lapse.js`, `afterglow.js`, `userland.js`, the GoldHEN payload, or the visual design. The only exploit-flow change is firmware-based module selection in `impl.js`; the cache manifest revision was updated so the console can refresh the changed file.

This build has passed static JavaScript, manifest-path, and ZIP-integrity checks, but has not been tested on a physical PS4. Keep the prior tested build for rollback.
