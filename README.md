# My Watch

A 3D CAD model of an openworked, hand-wound mechanical watch with a 41 mm faceted cushion case and an integrated metal bracelet. Modelled in Python with [CadQuery](https://github.com/CadQuery/cadquery).

![Angled view of the watch](faceted_angle.png)

![Front view of the watch](faceted_front.png)

## Features

- Faceted cushion case with a stepped round bezel
- Integrated bracelet with V-shaped shoulders and a clasp
- Openworked movement: mainspring barrel, gear train, escapement and balance
- Crown connected to the mainspring through a winding train

## Files

| File | What it is |
|---|---|
| `faceted_watch.step` | The full assembly, for FreeCAD, Fusion 360, SolidWorks and other CAD tools |
| `faceted_watch.py` | CadQuery source for the model |
| `watch_simulate.FCMacro` | FreeCAD macro that animates the movement |

## Gear train

| Item | Value |
|---|---|
| Beat rate | 21,600 vibrations per hour |
| Seconds wheel | 1 turn per minute |
| Minute to hour ratio | 12:1 |
| Barrel | 1 turn per 8 hours |

## Animate it in FreeCAD

1. Open `faceted_watch.step` in FreeCAD.
2. Open `watch_simulate.FCMacro`.
3. Choose **Macro > Execute macro**. Execute it again to stop and reset.

Change `SPEED` near the top of the macro to run faster than real time.

## Rebuild from source

```bash
pip install cadquery
python -c "import faceted_watch as w; w.export('faceted_watch.step')"
```

## Limitations

This is a display model, not a watch ready for manufacture.

- Gear teeth and escapement geometry are simplified.
- There is no time-setting mechanism.
- Strength, tolerances and physics have not been analysed.
- The animation is visual only, not a physics simulation.
