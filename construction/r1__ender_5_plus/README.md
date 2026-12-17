# r1 – Ender 5 Plus reference model (third-party)

Reference CAD of the **Creality Ender 5 Plus**, the printer this project converts.
It is used only as context for designing our own parts (toolhead `a1`, camera holder, …).

> **The model files are not stored in this repository.**
> They belong to their creator and GrabCAD's terms do not allow re-uploading
> another user's model elsewhere. Download them yourself (free GrabCAD account)
> and drop them into this folder; they are git-ignored here.

## Original model

| | |
|---|---|
| **Title** | ENDER 5 PLUS |
| **Author** | Mr Josh (GrabCAD) |
| **Published** | 25 June 2023, files updated 7 July 2023 |
| **Source** | <https://grabcad.com/library/ender-5-plus-5> |
| **Formats** | SolidWorks assembly + parts (`MAIN ASSY - STOCK.SLDASM`), STEP (`MAIN ASSY - STOCK.STEP`) |
| **Terms** | [GrabCAD Terms of Use](https://grabcad.com/terms), [how GrabCAD models may be used](https://help.grabcad.com/article/246-how-can-models-be-used-and-shared) |

The author credits Zane Kincaid's GrabCAD model, from which some parts were taken or measured.

Note from the author: the frame is modelled with **Bosch Rexroth 20x20** profile,
not the standard 20x20 V-slot/T-slot profile of the real printer, so slot geometry is slightly off.

## Setup

1. Sign in on GrabCAD and download the model from the link above ("Download files").
2. Extract the archive into this folder so that it contains `ENDER 5 PLUS/…`
   (with `MAIN ASSY - STOCK.SLDASM` and `MAIN ASSY - STOCK.STEP`).
3. In SolidWorks, insert `MAIN ASSY - STOCK.SLDASM` (or the STEP) as a fixed,
   lightweight component next to `a1__extendable_toolhead.SLDASM` and mate the
   toolhead to the X carriage. If parts show as missing links, re-point them to
   the extracted folder (or use the STEP).

This folder is not covered by the repository's CERN-OHL-S v2 licence. See `NOTICE.md`.
