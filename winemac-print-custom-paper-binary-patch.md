# winemac.so: the print panels open on a custom paper size (binary change, no source diff)

The native macOS print dialog of CrossOver 23.7.1 (`__cx_native_print_dialog`, `_macdrv_cx_native_print_dialog_setup` in `winemac.so`) is not in CodeWeavers' published
`crossover-sources-23.7.1`, so this change is given as bytes. Library: `Contents/SharedSupport/graphite/lib/wine/x86_64-unix/winemac.so`, after our earlier changes to it.

What it does, as C:

    /* form name empty: no search in the printer's paper list. dm = the DEVMODE fields, dm->dmPaper* in 0.1 mm */
    if (dm && (dm->dmFields & (DM_PAPERSIZE | DM_PAPERLENGTH | DM_PAPERWIDTH)) == (DM_PAPERLENGTH | DM_PAPERWIDTH) &&
        dm->dmPaperWidth > 0 && dm->dmPaperLength > 0 && (create = dlsym(RTLD_DEFAULT, "PMPaperCreateCustom")))
    {
        PMPaperMargins margins = {0, 0, 0, 0};
        PMPaper paper = NULL;
        if (!create(printer, CFSTR("*"), CFSTR("*"), (dm->dmPaperWidth * 16 + 1) * 72.0 / (254 * 16), (dm->dmPaperLength * 16 + 1) * 72.0 / (254 * 16), &margins, &paper))
            state->paper = paper;
    }

| File offset | Old | New |
|---|---|---|
| `0x5f84` | `0f 84 16 03 00 00` (je 0x62a0) | `0f 84 76 c5 ff ff` (je 0x2500) |
| `0x2500` to `0x25aa` | 171 zero bytes | the code above; source `wmp_custompaper.asm` |
| `0x3e93e` | `e8 8d fa ff ff` (call 0x3e3d0) | `e8 bd 39 fc ff` (call 0x2300) |
| `0x3e367` | `4c 89 e7 e8 43 6b 01 00` (mov rdi,r12; call PMRelease) | `e8 bf 3f fc ff 90 90 90` (call 0x232b) |
| `0x2300` to `0x239d` | 158 zero bytes | the code below; source `wmp_printer.asm` |
| `0x5f2f` | `e8 6a e8 04 00` (`CFStringCreateWithCharactersNoCopy`) | `e8 64 e8 04 00` (`CFStringCreateWithCharacters`) |
| `0x78d9` | `75 4a` (jne 0x7925) | `eb 4a` (jmp 0x7925) |

Second part, after OK in the Print window (not Page Setup): the user's choice is in the session, so the session is asked instead of the page format.

    /* instead of PMPageFormatGetPrinterID([info PMPageFormat], &id) first */
    PMSessionGetCurrentPrinter([info PMPrintSession], &printer); id = PMPrinterGetID(printer);

Third part, before the window opens: the NSPrinter was found by its display name, which two queues can share.

    /* after [info setPrinter:]; printer = the queue of the DEVNAMES */
    if (PMSessionGetCurrentPrinter([info PMPrintSession], &current) || !CFEqual(PMPrinterGetID(current), PMPrinterGetID(printer)))
        PMSessionSetCurrentPMPrinter([info PMPrintSession], printer);

The printer id string made in the setup is a copy now; it used to point into the buffer that later receives the new name.

`InputSlot` (the paper tray) is no longer read back. It was returned as a 64-bit pointer in a 32-bit field; clean-up then freed the lower half of the address.

sha256 before `0e0dcfca51e2f11b1fcc0086c92cd7e13640141297566019f84fc66918b8945c`, after `5bc07db0950ae9074b07dbe34629ff66a2b49465a48f25fa2eebad98cdf183a3` (both before re-signing).
