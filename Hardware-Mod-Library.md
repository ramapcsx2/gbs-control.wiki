This page lists all of the known modifications which people have attempted on the GBS82XX series boards, what they do, and if they should be performed or not.

|Key| |
|---|---|
| **!** | Essential/recommended |
| **O** | Optional |
| **X** | Not needed/Do not do/Depreciated |````

|Mod Description | _GBS8220_|_GBS8200_ |_GBS8200(2017)_| Effect/Issue Fixed by Mod |
|----------------|----------|---------|---------------|---------------------------|
|Jump debug pins | ! | ! | ! | Puts board into debug mode for GBSC |
|Foil tape over analog signal lines | O | O | O | This was fixed in software |
|Remove C11 |! |X | !| [Removes noise from image](https://github.com/ramapcsx2/gbs-control/wiki/GBS-8200-Variants) |
|Remove R32 | | | | Fixes termination |
|Remove all three pots |O |O | O| [Fixes Color levels](https://github.com/ramapcsx2/gbs-control/wiki/RGB-Potentiometers) |
|Replace C33 and C35 with 1nf (1000pf) caps| !|! |! | [Fixes Sync lines (bye bye sync stripper!)](https://github.com/ramapcsx2/gbs-control/wiki/Sync-on-Green-Capacitor-Replacements) |
|Replace R34 with 75ohm resistor | | | | Fixes termination |
|Replace L1 L2 L3 with 220R 100v ferrite beads | | | | |
|Replace R58 with ferrite bead | | | | |
|Replace C11 with 16V, 22uF tantalum bead cap | X | O | X | Ok on 8200 v3 boards, otherwise remove c11 |
|Add 10uf tantalum cap on LDO input | | | | |
|Add 22uf tantalum cap on LDO output | | | | |
|Add 22uf ceramic caps under stock electrolytic caps (x7) C3 C4 C5 C6 C7 C65 C66 | | | | Decoupling?? |
|Add 100n cap between R59 and R58 | O | X | O | Decouple charge pump |
|Add 100ohm resistor across sync and ground for RGBs input | ! | ! | ! | Helps correct sync level |
|Add wire to ground on component input shielding| O | O | O | |
|Add a Sync Stripper circuit to RGBs input | O | O | O | Only needed if you don't replace C33 & C35 |