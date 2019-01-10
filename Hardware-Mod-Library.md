This page lists all of the known modifications which people have attempted on the GBS82XX series boards, what they do, and if they should be performed or not.

|Key| |
|---|---|
| **!** | Essential/recommended |
| **O** | Optional |
| **X** | Not needed/Do not do/Depreciated |````

|Mod Description | _GBS8220_|_GBS8200_ |_GBS8200(2017)_| Effect/Issue Fixed by Mod |
|----------------|----------|---------|---------------|---------------------------|
|Jump debug pins | ! | ! | ! | Puts board into debug mode for GBSC |
|Add 100ohm resistor across sync and ground for RGBs input | ! | ! | ! | Corrects sync level for 75 Ohm sources |
|Replace C33 and C35 with 1nf (1000pf) caps| !|! |! | [Fixes Sync lines (bye bye sync stripper!)](https://github.com/ramapcsx2/gbs-control/wiki/Sync-on-Green-Capacitor-Replacements) |
|Remove C11 | O | O | O | [Removes noise from image](https://github.com/ramapcsx2/gbs-control/wiki/GBS-8200-Variants) |
|Remove the 3 RGB potentiometers, replace with direct link |O |O | O| [Fixes Color levels](https://github.com/ramapcsx2/gbs-control/wiki/RGB-Potentiometers) |
|Replace R34 with 75 Ohm resistor | O | O | O | Alternative 75 Ohm (total) termination, permanent |
|Replace L1 L2 L3 with 220R 100v ferrite beads | | | | Not recommended until testing has concluded |
|Replace R58 with 120 Ohm ferrite bead | O | X | X | Only applicable on the first board revision with 2 outputs |
|Replace C11 with 16V, 22uF tantalum bead cap | O | O | O | Alternative to removing C11 |
|Add 10uf tantalum cap on LDO input | | | | |
|Add 22uf tantalum cap on LDO output | | | | |
|Add 22uf ceramic caps under stock electrolytic caps (x7) C3 C4 C5 C6 C7 C65 C66 | | | | Decoupling?? |
|Add 100n cap between R59 and R58 | O | X | O | Decouple charge pump |
|Foil tape over analog signal lines | O | O | O | This was fixed in software |
|Add wire to ground on component input shielding| O | O | O | |
|Add a Sync Stripper circuit to RGBs input | O | O | O | Only needed if you don't replace C33 & C35 |