# Mecanum Wheel Study

A mecanum wheel you can 3D print yourself. A set of four cost my classmates about $90 AUD, which I could not afford, so I designed one students can make for the cost of filament and a bag of M3 screws.

![From geometry to printed part and back](images/design-loop.svg)

**[Read the write-up](https://john-a-chen.github.io/projects/mecanum-wheel-study.html)** · **[Try the geometry calculator](https://john-a-chen.github.io/projects/mecanum-geometry.html)**

**Status:** not ready to use yet. The first print was on 20 November 2026. Both hub plates came out well, but the rollers were stringy with uneven ends and need a reprint.

## Print one

One wheel is two hub plates and eight rollers.

| Part | Print | Edit |
| --- | --- | --- |
| Hub plate, current | `cad/hub-plate-8-roller-square-v4.3mf` or `.STEP` | `cad/hub-plate-8-roller-square-v4.SLDPRT` |
| Roller | `print/roller-31mm-arc.STEP` | `cad/roller-31mm-arc.SLDPRT` |

- Do not stand the rollers on end without support. That is what failed for me. Try a brim, or lay them down.
- Four bolts through the raised bosses hold the two plates together.
- Hard plastic slips on smooth floors. The plan is to cover each roller in heat-shrink tubing.

There is no tested print profile or assembly guide yet. A few files in `print/` are older hub designs with a hex bore.

## Where things are

```text
cad/      SolidWorks files, with STEP and SAT copies of some
print/    files for printing
images/   pictures and sketches
```

To change the wheel, open `cad/wheel-assembly-8-roller.SLDASM` in SolidWorks.

## What comes next

- Reprint the rollers, then assemble and roll test the wheel.
- Compare it with a commercial wheel under load.
- Write an assembly guide.

## License

See [LICENSE](LICENSE).
