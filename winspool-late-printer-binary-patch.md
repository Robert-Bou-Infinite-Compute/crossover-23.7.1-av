# winspool: a printer added while the application runs (binary patch)

Graphite SE for Mac runs in a CrossOver 23.7.1 Wine bundle. When the user picks a printer in the native macOS print panel that Wine
does not know yet (added in macOS after the application started), CrossOver's Mac driver calls `__wine_add_cups_printer(name)` in
`winspool.drv` and opens the printer again. That export and its unix side (unix call 4 in `winspool.so`) are **not part of the
published `crossover-sources-23.7.1`**, so this change is given as bytes against CodeWeavers' shipped CrossOver 23.7.1 binaries
rather than as a source diff.

## What was wrong
- `winspool.drv`: the chosen printer name was converted to UTF-8 but never placed in the parameter block (its name field stayed NULL),
  so the unix side looked up the CUPS **default** printer instead of the chosen one.
- `winspool.so`: for the printer it found, the description (`printer-info`) and location (`printer-location`) were looked up with that
  printer's option count over the option array of the **first** printer in the CUPS list, and the name was copied with the **first**
  printer's name length (a long name was cut and ran into the next string).
- `winspool.so`: a printer whose `printer-type` has bit `0x2000000` returned success without filling the output buffer.

## The change
| File (in the bundle) | File offset | Stock bytes | New bytes | Effect |
|---|---|---|---|---|
| `lib/wine/i386-windows/winspool.drv` | `0x16d24` | `89 45 d0` | `89 45 e4` | store the converted name in the parameter block's name field (`[ebp-0x1c]`) |
| same | `0x16dbc` | `8b 45 d0` | `8b 45 e4` | free it from there |
| `lib/wine/x86_64-unix/winspool.so` | `0x3399` | `0f 85 fa 01 00 00` | `0f 85 66 00 00 00` | the `0x2000000` case returns STATUS_NOT_FOUND instead of an unfilled success |
| same | `0x33ab` | `48 8b 45 d0` | `4c 89 e8 90` | `printer-info` from the printer found (`mov rax, r13`) |
| same | `0x3419` | `48 8b 45 d0` | `48 8b 45 c8` | `printer-location` from the printer found |
| same | `0x346f` | `48 8b 45 d0` | `48 8b 45 c8` | the name length from the printer found |

| File | Stock sha256 (CrossOver 23.7.1) | Patched sha256 |
|---|---|---|
| `winspool.drv` (192,016 bytes) | `48c1b986382001c6989937047f52fd6e2d842508e382bad4645b5b2cc8f9b507` | `8e19a749f6ecd69307683e5eebcda0087ff66ce1a71777ac80fa1dde598c4abf` |
| `winspool.so` (53,440 bytes) | `86d6399dc4b87319639a389c3cc930d77f0c57e60b74e051931063981aa41acc` | `20fa5b6631ecd1155adda7386026a4277c42e9e07a56c3d06d937f8bfda663f3` (before re-signing) |

No other byte changes. The `.drv` carries CodeWeavers' Authenticode signature, which this change invalidates (Wine does not check it);
the `.so` is re-signed after patching. Other copies of these files in the bundle are unchanged.
