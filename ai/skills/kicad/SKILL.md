---
name: kicad
description: Validate KiCad schematics and PCBs (ERC/DRC) and run SPICE simulations with ngspice. Use whenever the user mentions KiCad, .kicad_sch, .kicad_pcb, ERC, DRC, schematic validation, netlists, SPICE, ngspice, .tran/.ac/.dc directives, circuit simulation, or asks to check/fix/simulate a circuit.
---

# KiCad + ngspice workflow

Drive KiCad headlessly via `kicad-cli` and simulate with `ngspice`. Works whether
or not the GUI is open. No MCP server is used or needed — KiCad 10 has no
schematic IPC API (that arrives in KiCad 11), so `.kicad_sch` is read/written as
S-expression text directly. Do not suggest installing a KiCad MCP server.

## Environment (verified working on this machine)

| Tool | Version | Path |
|---|---|---|
| KiCad CLI | 10.0.6 | `/usr/bin/kicad-cli` |
| ngspice | 47 | `/usr/bin/ngspice` |
| python3 | 3.14.7 | numpy 2.5.3, matplotlib 3.11.2 |
| uv | — | `/usr/bin/uv` |

KiCad SPICE-aware symbols: `~/CODING/kicad-symbols/Simulation_SPICE.sp`

## The user is a SPICE beginner

Explain concepts rather than assuming them. Define terms on first use (netlist,
analysis directive, operating point, transient). Show the actual command and
interpret the output for them. Don't dump a netlist without saying what it means.

## Core loop

```bash
# 1. Validate — ALWAYS do this before simulating
kicad-cli sch erc --format json --severity-all --exit-code-violations \
  -o /tmp/erc.json design.kicad_sch

# 2. Export a SPICE netlist
kicad-cli sch export netlist --format spice \
  -o /tmp/design.cir design.kicad_sch

# 3. Simulate headless, batch mode (-b)
ngspice -b -r /tmp/result.raw /tmp/design.cir

# 4. Analyze / plot — see "Getting data out" below
```

PCB side (when relevant): `kicad-cli pcb drc --format json --severity-all
--schematic-parity --exit-code-violations -o /tmp/drc.json board.kicad_pcb`.
`--schematic-parity` checks board-vs-schematic consistency — use it after
schematic edits.

## Reading ERC output

`--format json` emits structured violations: `severity`, `type`, `description`,
`items[]` with `pos` (x/y in mm) and `uuid`. Use the `uuid` to locate the exact
symbol in the `.kicad_sch`. Re-run ERC after every fix to confirm.

Note `ignored_checks` in the JSON — checks set to "ignore" in project settings.
`simulation_model_issue` is commonly ignored by default; when the user wants to
simulate, that check is worth enabling (it flags SPICE model problems in ERC).

Common violation → fix:
- `power_pin_not_driven` → add a `PWR_FLAG` symbol on the net, or set the
  offending power symbol's pin type to "power output".

## The schematic → netlist gap (most important thing to check)

A schematic that draws correctly is NOT a netlist that simulates. Expect these
defects on first export and fix them in the `.kicad_sch`:

1. **No component values.** Export yields `R1 +5V net R` instead of `R1 +5V net 1k`.
   Assign real values in each symbol's Value field.
2. **No SPICE models.** `D1 ... LED` needs a `.model` card. The 2N2219 in the
   export is a *name reference only* — no model card is emitted. Either use
   symbols from the `Simulation_SPICE` library, or add `.include` / `.model`
   lines. KiCad's SPICE model editor is per-symbol via the Sim.* fields.
3. **Power symbols don't create sources.** `+5V` / `GND` power symbols define
   nets, not voltage sources. A `V` source must be added explicitly, or the
   netlist has no excitation.
4. **No analysis directive.** Without `.tran` / `.ac` / `.dc` ngspice has
   nothing to run. Add via a text note on the schematic or a `.control` block.

## Beginner gotchas (verified)

- **The DC operating point trap.** With `V1 in 0 DC 5`, ngspice computes the DC
  operating point *first*, so a capacitor starts already fully charged and the
  transient is a flat line. Use `PULSE(0 5 0 1u 1u 1 2)` to see real charging,
  or add `uic` to the `.tran` line. This confuses nearly everyone first time.
- `ngspice -b` (batch) is the non-interactive mode; `-r file.raw` writes results.
  Without `-r`, output only goes to stdout.
- Ground must be node `0`. KiCad's `GND` symbol maps correctly; a custom
  ground symbol may not.
- Convergence failures (`no convergence`, `singular matrix`) usually mean a
  floating node, a missing ground, or an ideal voltage source shorted across
  another. Add a large resistor to ground on floating nodes to diagnose.

## Getting data out for analysis

Two options, both verified:

**Dependency-free (preferred default).** Have ngspice write plain text columns,
then numpy + matplotlib (already installed):

```spice
.control
run
set wr_vecnames
wrdata /tmp/out.txt v(out) i(v1)
.endc
```
Read with `numpy.loadtxt('/tmp/out.txt')` — column 0 is the sweep var (e.g.
`time`), then one pair of (value, name) columns per requested vector.

**spicelib** for rich rawfile access (install into an isolated venv, not system
python):

```bash
uv venv /tmp/spice-venv --quiet
uv pip install --python /tmp/spice-venv/bin/python spicelib --quiet
```
```python
from spicelib import RawRead
r = RawRead('/tmp/result.raw')
r.get_trace_names()          # ['time', 'v(in)', 'v(out)', 'i(v1)']
r.get_trace('V(out)').get_wave()
```

Prefer a project-local venv created with `uv` over polluting system python.

## Working practice

- Copy schematics to `/tmp` before destructive experiments; edit in place only
  when the user wants the change kept.
- KiCad keeps `*-backups/` dirs; those are safe to ignore, not source of truth.
- A project's `.kicad_pro` holds ERC severity settings — a "clean" ERC on one
  project may just mean checks are disabled, not that the design is sound.
  Compare `ignored_checks` before declaring success.
- Always re-run ERC after editing a schematic and report the before/after count.
- Simulation is only as good as the models. State clearly when a result rests
  on a placeholder model or a default value, rather than presenting it as real.
