This page lists all of the known modifications which people have attempted on the GBS82XX series boards, what they do, and if they should be performed or not.   
Note that in most cases, gbscontrol will work without any of these modifications.   

|Key| |
|---|---|
| **!** | Essential/recommended |
| **O** | Optional |
| **X** | Not needed/Do not do/Depreciated |````

|Mod Description | _GBS8220_|_GBS8200_ |_GBS8200(2017)_| Effect/Issue Fixed by Mod |
|----------------|----------|---------|---------------|---------------------------|
|Add 100ohm resistor across sync and ground for RGBs input | ! | ! | ! | Corrects sync level for 75 Ohm sources (such as game consoles) |
|Replace R34 with 75 Ohm resistor | O | O | O | Permanent 75 Ohm termination, instead of the mod above |
|Replace C33 and C35 with 1nf (1000pf) SMD capacitors (0605/0805 50V C0G)| X|X |X | [Deprecated Sync fix](https://github.com/ramapcsx2/gbs-control/wiki/Sync-on-Green-Capacitor-Replacements) |
|Remove C11 | O | O | O | [Stabilizes 1.8V LDO, removes noise from image](https://github.com/ramapcsx2/gbs-control/wiki/GBS-8200-Variants) |
|Replace C11 with 22uF (6.3V to 16V) electrolytic cap | O | O | O | Alternative to removing C11 |
|Remove the 3 RGB potentiometers, replace with direct link |O |O | O| [Fixes Color levels](https://github.com/ramapcsx2/gbs-control/wiki/RGB-Potentiometers) |
|Replace L1 L2 L3 with 220R 100v ferrite beads | X | X | X | Not recommended until testing has concluded |
|Add 10uf / 22uf ceramic SMD capacitors in parallel to stock ones (x4) C23, C41(alternative: C43), C42, C48 | O | O | O | [Provide local charge reservoir to help power supply bypassing. Can reduce noise in the image](https://github.com/ramapcsx2/gbs-control/wiki/Power-supply-bypass-capacitors) |
|Replace R58 with 120 Ohm ferrite bead | O | X | X | Only applicable on the first board revision with 2 outputs |
|Add 100n cap between R59 and R58 | O | X | X | Decouple charge pump. Necessary if you install the 120 Ohm bead |
|Foil tape over digital signal lines | X | X | X | This was fixed in software (SDRAM delays) |
|Add a Sync Stripper circuit to RGBs input | O | O | O | Only needed if sync never quite stable |