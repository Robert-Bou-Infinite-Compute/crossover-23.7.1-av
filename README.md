# crossover-23.7.1-av

Eight changes to Wine, as shipped in **Graphite SE 13.0.92 for Mac** (Ashlar-Vellum; the first two since 13.0.90.2, the next three since 13.0.90.3, the sixth since 13.0.91, the last two since 13.0.92). Graphite SE for Mac runs in a
CrossOver 23.7.1 Wine bundle. Wine is licensed under the GNU Lesser General Public License, version 2.1 or later
([`COPYING.LIB`](COPYING.LIB)).

Base source: CodeWeavers `crossover-sources-23.7.1.tar.gz` (public, from codeweavers.com;
sha256 `aa85487b0c80c97a0ddb8a8b9aaab1a720772af275af92d9997dded2bd15bf15`) = `wine-8.0.1-8902-g25513c13921`.
Apply the six diffs with `patch -p1` in its extracted `sources/` folder. The winspool change and the print-panel change are in code CodeWeavers does not publish,
so they are given as bytes against the shipped binaries ([`winspool-late-printer-binary-patch.md`](winspool-late-printer-binary-patch.md),
[`winemac-print-custom-paper-binary-patch.md`](winemac-print-custom-paper-binary-patch.md)).

| Diff | File | Change |
|---|---|---|
| [`winemac-never-confine.diff`](winemac-never-confine.diff) | `wine/dlls/winemac.drv/cocoa_app.m` | The Mac driver never confines the mouse pointer (a stale screen rectangle after a display change could trap it in one window). Ships in `lib/wine/x86_64-unix/winemac.so`. |
| [`ntdll-standard-info-plain-fstat.diff`](ntdll-standard-info-plain-fstat.diff) | `wine/dlls/ntdll/unix/file.c` | `NtQueryInformationFile(FileStandardInformation)` takes its data from a plain `fstat()`, without reading the `user.DOSATTRIB` extended attribute it never uses (one network round trip per call on an SMB share). Ships in `lib/wine/x86_64-unix/ntdll.so`. |
| [`wineps-custom-page-size.diff`](wineps-custom-page-size.diff) | `wine/dlls/wineps.drv/ps.c` | A custom paper size (no named paper; length and width given) is written into the PostScript job as its real size: `%cupsJobTicket: media=Custom.<w>x<l>` and a `*PageSize Custom` feature with `setpagedevice`, both in points (rounded up to 0.01 pt). Before, the job carried a stale named paper, and the print came out blank or at the wrong size. Named papers are unchanged. Ships in `lib/wine/i386-windows/wineps.drv`. |
| [`winspool-late-printer-binary-patch.md`](winspool-late-printer-binary-patch.md) | `lib/wine/i386-windows/winspool.drv`, `lib/wine/x86_64-unix/winspool.so` (binary; not in the published sources) | A printer added in macOS while the application runs, then chosen in the print panel, is added to Wine under its own name, description, location and PPD (before: the CUPS default printer's, or a cut name that ran into another printer's description, so the print went nowhere). |
| [`winemac-c5-key-block.diff`](winemac-c5-key-block.diff) | `wine/dlls/winemac.drv/cocoa_window.m` | Key presses that the application would read as a different command are dropped with one beep per press: Command plus Shift, Control or Option on one of the application's command keys; Control+Shift (without Command) on the same keys except `,` `.` `K` `L`; Option-Delete. With CrossOver's Command-as-Control+Shift mapping the extra modifier was lost, so for example Shift-Command-S saved in place. Ships in `lib/wine/x86_64-unix/winemac.so`. |
| [`winemac-cq-panel-quit.diff`](winemac-cq-panel-quit.diff) | `wine/dlls/winemac.drv/cocoa_app.m` | Quit is refused with a beep while a native macOS panel (Open, Save, Print, Page Setup) is up. Before, the application hung for good: macOS waited for the Windows thread's answer inside the panel's modal loop, and that thread waited for the panel. Quit works again as soon as the panel is closed. Ships in `lib/wine/x86_64-unix/winemac.so`. |
| [`winemac-print-custom-paper-binary-patch.md`](winemac-print-custom-paper-binary-patch.md) | `lib/wine/x86_64-unix/winemac.so` (binary; not in the published sources) | The macOS Print and Page Setup panels open on the custom paper size of the document. Before, a custom size reached the panel without any paper, and macOS took its default. The printer chosen in the Print panel now gets the job for every paper size (before, the printer stored in the document got it). A paper tray chosen in the Print panel is ignored (before, the application froze or ended). |
| [`user32-dde-unicode-execute.diff`](user32-dde-unicode-execute.diff) | `wine/dlls/user32/dde_server.c` | A DDE command that arrives as Unicode is recognised by its first character only. Before, one character above 0xFF (for example Ω in a file name) made Wine read the command as 8-bit text and cut it after the first letter, so a double-clicked document did not open. Ships in `lib/wine/i386-windows/user32.dll` and, as the same file, in `drive_c/windows/syswow64/user32.dll` of the bottle. |

**The key-block change as shipped (binary).** The shipped `winemac.so` also contains CrossOver code that is not in
`crossover-sources-23.7.1` (the Command-as-Control+Shift option, the native macOS menu bar, a different default key map), so the diff
above is the source equivalent and the bytes are given here. File `lib/wine/x86_64-unix/winemac.so` (thin x86_64 Mach-O, 633,760 bytes,
`__TEXT` at file offset 0); input = the shipped library with the pointer change above (sha256
`e4da78a5c034b1e4954100cae86f6c1463e17f963fa70ffdf8ad9281b71b0b35`), output sha256
`adad109d96536bb26461f8db0af1770b0f936c4445c47564d15f977d264740d0` (145 bytes differ), before signing:
- file offset `0x4c41f` in `-[WineWindow postKeyEvent:]`, right after `[self flagsChanged:theEvent]`: `41 89 c0 41 81 e0 18 00 10 00`
  (`mov r8d,eax; and r8d,0x100018`) becomes `e9 dc 5f fb ff 90 90 90 90 90` (`jmp 0x2400` + 5 `nop`);
- file offset `0x2400`: 167 bytes in the zero padding of `__TEXT` between the load commands and `__text` (147 bytes of code + the
  marker `GSE13-C5-KEYBLOCK-1` and a zero byte). The code applies the rule of `graphite_blocked_key()` in the diff to the event's type,
  key code and modifier flags; for a blocked key-down it sets `allowKeyRepeats = NO`, calls `NSBeep()` and returns from `postKeyEvent:`;
  otherwise it runs the two displaced instructions and jumps back to `0x4c429`. It references only `0x7a438` (the `allowKeyRepeats` ivar
  offset), `0x54b82` (the `NSBeep` stub) and `0x4c429`.

**The panel-quit change as shipped (binary).** Same file; input = the output of the key-block change above (sha256
`adad109d96536bb26461f8db0af1770b0f936c4445c47564d15f977d264740d0`), output sha256
`0e0dcfca51e2f11b1fcc0086c92cd7e13640141297566019f84fc66918b8945c` (74 bytes differ), before signing:
- file offset `0x3a4f0`, the first bytes of `-[WineApplicationController applicationShouldTerminate:]`: `55 48 89 e5 41 57`
  (`push rbp; mov rbp,rsp; push r15`) becomes `e9 bb 7f fc ff 90` (`jmp 0x24b0` + `nop`);
- file offset `0x24b0`: 74 bytes in the same zero padding (53 bytes of code + the marker `GSE13-CQ-PANELQUIT-1` and a zero byte). The code runs
  the three displaced instructions and asks `[NSApp modalWindow]`. If there is one, it calls `NSBeep()` and returns `NSTerminateCancel`;
  otherwise it jumps back to `0x3a4f6`. It references only `0x6c028` (`NSApp`), `0x78fd8` (the selector `modalWindow`), `0x6c1e8`
  (`objc_msgSend`), `0x54b82` (the `NSBeep` stub) and `0x3a4f6`.

**The user32 change as shipped (binary).** File `lib/wine/i386-windows/user32.dll` (1,752,608 bytes); input = CodeWeavers' shipped library (sha256
`bc00de2900f9497b34c83bf2d83c91a7521309fc3f78b3f5226e54b077980e4d`), output sha256
`3d0e97ff9772388994986a5d5c9c705cb769a84c551aef2d2eaa1008a05acf42` (2 bytes differ): file offset `0x1ffba`: `8d 14 57` becomes `8d 57 02`, so the
search for a character above 0xFF ends after the first one.
