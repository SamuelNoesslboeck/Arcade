# Arcayde

Robotics project that upgrades an old 3D printer (Creality Ender 5 Plus) to play board games.

## Repository layout

- `construction/<id>__<name>/` – SolidWorks assemblies (`a1`) and their parts (`a1.1`, `a1.2`, …);
  standard hardware lives in `n__standard/` (`a1.n1`, …).
  - `a1__extendable_toolhead/` – extendable toolhead.
  - `r1__ender_5_plus/` – third-party reference model of the printer (`r` = reference, not part of our design; files kept local).

## Credits

- **Ender 5 Plus CAD model** by **Mr Josh** on GrabCAD:
  <https://grabcad.com/library/ender-5-plus-5>. Used as a design reference only;
  not redistributed here and not covered by this repo's licence.
  See [`construction/r1__ender_5_plus/NOTICE.md`](construction/r1__ender_5_plus/NOTICE.md).

## License

Our own designs are licensed under CERN-OHL-S v2 (see `LICENSE`). Third-party
material keeps its original terms, as noted in its folder.
