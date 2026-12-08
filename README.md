# Servo Bracket — Dual-Support Mount

A 3D-printed bracket that adds a second pivot point opposite a hobby servo's output shaft, converting a cantilevered load into a properly supported axis.

Four printed parts, no fasteners and no bearings — the shaft is retained by a slide-in arc and a wedge.

Designed and printed for **Arwa**, a personal robotics project.

![Servo bracket — isometric view](media/cad-iso.png)

## The problem

A standard hobby servo drives its load from a single output shaft on one face. Anything mounted to that shaft — an arm, a pan mount, a gripper — is supported at one end only.

That makes the load a **cantilever**. Any force at the far end of the arm produces a bending moment carried entirely by the output shaft and, behind it, by the servo's internal gear train and its small output bearing. Neither is designed for radial load; they are designed to transmit torque. Under repeated side loading this shows up as backlash, wobble, gear wear, and eventually a stripped output gear.

## The design

The bracket wraps the servo body and provides a **second pivot on the opposite face**, coaxial with the output shaft.

![Front view showing both support points](media/cad-front.png)

With supports on both sides, the arm no longer hangs off a single shaft — it turns about a **fully constrained axis**. The bending moment is reacted by the bracket structure across both support points instead of being fed back into the servo's gearbox. The output shaft is left doing what it is built for: delivering torque.

![Rear view](media/cad-rear.png)

## Parts

| Part | Role |
|---|---|
| `servo-bracket.stl` | Main body. Captures the servo and carries both support points. |
| `shaft.stl` | Idler shaft on the rear face. Mirrors the circular horn that ships with the servo, but on the opposite side. Rotates in the body. |
| `holder.stl` | Arc-shaped retainer. Slides in and closes around the shaft, holding it against the body. |
| `holder-mount.stl` | Wedge. Slides in behind the retainer and locks it in position. |

### Why it splits this way

The rear pivot has to be *retained* — the shaft cannot simply drop into an open pocket, or it lifts out under load. The usual answer is a screwed-on cap or a circlip, both of which mean hardware and a fastener pattern.

Instead the retainer is an **open arc**, so it can slide in laterally and close around the shaft after the shaft is seated. A second part then wedges in behind it, taking up the clearance the arc needed to slide in and locking the assembly.

The result is a joint assembled entirely from printed parts by hand, with nothing to source and nothing to thread. Every part also prints flat, without support material.

## Manufacturing

Printed on a Creality Ender 3 V3 in PLA.

![Printed part](media/printed-part.jpg)

| Setting | Value |
|---|---|
| Material | PLA |
| Layer height | 0.2 |
| Infill | 15% |
| Supports | yes |

## Limitations

- The shaft turns directly against printed PLA. This is a plain bearing with no rolling element, so friction and wear are higher than a proper bushing. Fine at the loads this bracket is meant for; a pressed-in brass bushing or a small ball bearing would be the upgrade for continuous motion or higher load.
- The wedge relies on print tolerance. On a machine with different dimensional accuracy, the fit may need the clearance adjusted before it locks correctly.

## Files

- `cad/` — STL files, ready to print
- `media/` — CAD views and photographs of the printed parts

SolidWorks source files are not published.

---

**Author:** Huthaifa Foudeh — Mechanical Engineering, Robotics & Autonomous Systems

## License

[CC BY-NC 4.0](LICENSE) - free to share and remix with credit, no commercial use.
