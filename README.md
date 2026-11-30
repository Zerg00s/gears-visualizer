# Gears & Pulleys Lab

An interactive 2D playground for learning how gears, belts and pulleys trade speed for strength. Build a machine, pick a motor, and watch it lift, pull or push real-size loads, from a feather to a car.

**Try it live: https://zerg00s.github.io/gears-visualizer/**

![Double gears lifting a 4 kg kettlebell with a tiny motor](docs/screenshots/double-gears.png)

The whole app is one file, `index.html`. It needs no build step, no install and no internet connection. Open it in any modern browser.

## What you can do

Drag gears, double gears, pulleys and motors onto the canvas. Gears snap together when their teeth touch, and dropping a part on another part's center puts both on one axle. Click any part to resize it, copy it or remove it.

Choose from four motors, from a 9 g Arduino servo to a factory motor, and set the power with the dial. Several motors can drive the same machine, and their strength adds up.

Lift, pull or push a feather, an apple, a 4 kg kettlebell, a person or a 1,200 kg car. Every load is drawn at its real size, and the machine moves out of the way so the load never runs into it.

The info card shows the effort, the heaviest load the machine can handle, the speed, the gear ratio and the torque. After every change it shows what got better or worse, as a percentage.

![A small gear driving a big one, with the before and after of a size change](docs/screenshots/gears.png)

## Examples

| Example | What it shows |
|---|---|
| Gears | A small gear turning a big one: slower, but six times stronger. |
| Double gears | Compound gears stacked in layers give 64 : 1 in a small space, so a tiny toy motor lifts a kettlebell. |
| Belt | A belt works like gears without teeth. A factory motor pulls a car. |
| Pulley block | Four rope lines share a car's weight. |
| Push | A pinion and a toothed bar turn spinning into pushing. |
| Build your own | A motor and an apple. The rest is up to you. |

![A pinion and toothed bar pushing a 75 kg person](docs/screenshots/push.png)

![A pulley block with four rope lines lifting a car](docs/screenshots/pulley-block.png)

## Real-world scale

One pixel is one millimeter. A ruler runs along the floor, the scale bar updates as you zoom, and the grid dots are 5 cm apart. Use the Compare buttons to stand an apple, a phone, a cat, a person or a car next to your machine.

![A cat, a person and a sedan at real size next to the machine](docs/screenshots/compare.png)

## Works on phones

On small screens the info card folds into a compact summary with a Details button. The toolbars scroll sideways, and each example zooms to fit. Drag with one finger to pan and pinch to zoom.

![The app on three phone screens](docs/screenshots/phone.png)

## Controls

| Action | Mouse and keyboard | Touch |
|---|---|---|
| Move a part | Drag it | Drag it |
| Select several parts | Drag across empty space, Shift+click, or Ctrl+A | |
| Pan | Right-drag or middle-drag | One finger on empty space |
| Zoom | Scroll wheel or the − / + buttons | Pinch |
| Start or stop the motor | Space or ▶ Start | ▶ Start |
| Delete the selected parts | Delete | 🗑 in the popup |

## How the physics works

Each motor follows a simple DC motor model. Its torque falls in a straight line from the stall torque at zero speed to nothing at top speed. The gear train multiplies the torque and divides the speed. Each gear mesh keeps 98% of the power and each belt keeps 96%. The simulation also includes the inertia of every part, a rope that can only pull, and friction for pulling and pushing. The motor and gear figures are close to real parts, but the app is built for learning, not for engineering design.
