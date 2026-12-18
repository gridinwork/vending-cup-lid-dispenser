# Cup & Lid Dispenser for a Vending Kiosk

A compact mechanism that stores four stacks (two of cups, two of flat lids) and releases **exactly one cup and one lid per order**. Each item drops through a clear sleeve into a removable tray. Each side is driven by a single small gearmotor with an encoder. There are no solenoids or pushers, and no part of the mechanism ever has to lift the stack.

![Cup & lid dispenser in operation](media/cup_lid_dispenser.gif)

Full video (82 s, 1080p): [media/cup_lid_dispenser.mp4](media/cup_lid_dispenser.mp4)

| Front | Back |
|---|---|
| ![Front overview](images/01_overview_front.jpg) | ![Back overview](images/02_overview_back.jpg) |

## What it is for

This module serves a self-service kiosk that hands out drinks or dry products in disposable cups. Each order needs one cup and its lid, delivered on demand. The design goals were:

- a large capacity, so that refills are rare;
- reliable separation of thin, nested plastic cups that tend to stick together;
- one actuator per side, with position feedback;
- service from the front, with no tools needed to refill.

## Key parameters

| Parameter | Value |
|---|---|
| Capacity | 2 × 70 cups + 2 × 70 flat lids (two independent sides, A and B) |
| Cup | 16 oz, rim Ø95 mm, base Ø60 mm, height 123 mm (nesting pitch 8 mm) |
| Lid | flat lid for Ø95 rim (nesting pitch 4.5 mm) |
| Mechanism envelope | approx. 270 × 250 × 1250 mm (W × D × H) |
| Frame | 20 × 20 aluminium profile, slot 6 |
| Drive | 1 × 12 V Ø25 mm gearmotor with encoder per side |
| Release cycle | ½ screw turn → 1 cup, next ½ turn → 1 lid |
| Cup knife / lid knife | 2.5 mm / 2.0 mm |
| Jaw stroke | 3.8 mm |
| Stock sensing | ToF distance sensor above every stack |
| Delivery sensing | reflective IR sensor in each tray cell |
| Controller | ESP32-S3 board, 24 V bus |

## How it works

![Separator plate, top view without stacks](images/05_separator_plate_top.jpg)

1. **Storage.** Each stack stands in a shaft made of stainless rods (cups) or in a clear tube (lids). A ToF sensor at the top measures the stack height, so the controller always knows how many items are left.
2. **Holding.** Two POM jaws sit under the rim of the bottom cup and carry the **entire stack**. The separator knives sit 0.5 mm lower and carry no load while the dispenser is idle.
3. **Drive.** The gearmotor turns two pinions (z28). One drives the cup ring gear (z110), the other drives the lid ring gear (z112). Each ring gear turns three separator screws (Ø12 gear, z10) placed around the stack.
4. **Separation of a cup.** Cams on the screws push the jaws open by 3.8 mm, and the stack settles onto the knife shelves. The knife enters under the rim of cup 2 and holds the stack. The lower turn of the screw thread strips cup 1 down by 14 mm and releases it.
5. **Drop.** The released cup falls through a clear sleeve into the front cell of the tray.
6. **Reset.** Springs close the jaws under the next rim, and the knife lowers the stack back onto the jaws. For more than 60 % of the cycle the stack hangs on the jaws, not on the knives.
7. **Lid.** The lid screws are offset by half a turn. During the second half-turn of the same motor, the 2 mm knife slips under the flange of lid 2 and lid 1 drops into the rear cell of the tray.
8. **Confirmation.** IR sensors in the tray confirm the cup and the lid. The encoder counts motor turns and stops the motor at the home angle.

| Separator close-up | Drive |
|---|---|
| ![Cup separator](images/03_cup_separator.jpg) | ![Drive](images/04_drive.jpg) |

| Lid separator | Tray and sensors |
|---|---|
| ![Lid separator](images/06_lid_separator.jpg) | ![Tray](images/07_tray_sensors.jpg) |

## Assemblies

| Assembly | Contents |
|---|---|
| Base plate | 248 × 265 × 3 mm aluminium. Carries both sides, the motor towers and the screw bearings |
| Cup separator (×2) | 3 single-piece POM screws (core + knife + cams + collar + gear), ring gear z110, 2 jaws with sliders in guides, 2 springs with M4 preload screws, arc frames on legs |
| Lid separator (×2) | 3 single-piece POM screws, ring gear z112, arc frames on legs |
| Drive (×2) | gearmotor with encoder in a clamp on a motor tower, 2 pinions z28 on one shaft |
| Stack shafts | 4 stainless Ø8 mm rods per cup stack, clamps; clear PETG loading tube per lid stack |
| Drop sleeves and tray | clear PETG sleeves, removable tray with separate cup and lid cells |
| Electronics | ESP32-S3 controller board, ToF sensors, IR tray sensors, DC-DC module |
| Frame | 2020 aluminium profile with brackets |

### Rigid structure

Each screw is one moulded part that runs from its bottom bearing on the plate up to its gear. The ring gear is clamped between the screw collars and top retaining washers, with 0.2 mm clearance on each side. The arc frames on legs, the screw shafts and the motor tower bolt together into one rigid unit on the base plate, so the gear mesh does not depend on the outer housing.

### Design checks

- Interference check in CAD for both sides at 72 screw angles (every 5°): jaws, rollers, springs, knives, rings, gears and stacks in motion. **No collisions.**
- Minimum clearance between the knife zones of adjacent screws: 1.7 mm.
- All gears on one side share the same module and screw gear size, so one motor can drive both the cup and the lid separator.

## Purchased components

| Component | Specification | Qty per unit |
|---|---|---|
| Gearmotor with encoder | 12 V, Ø25 mm (JGA25 type), sized for ~0.3–0.5 N·m | 2 |
| ToF distance sensor | VL53L1X module, I²C | 4 |
| Reflective IR sensor | TCRT5000 type, digital output | 4 |
| Compression spring | Ø5.8 × 0.5 mm wire, L 7–9 mm | 4 |
| Cam roller | Ø4 mm on Ø1.6 mm pin | 8 |
| Shaft | stainless Ø4 h8 × 70 mm | 12 |
| Rod | stainless Ø8 × 525 mm, AISI 304 | 8 |
| Preload screw kit | M4 × 20 DIN 912 + washer + lock nut | 4 |
| Aluminium profile | 20 × 20, slot 6, with corner brackets and T-nuts | 1 set |
| Controller | ESP32-S3 module on a custom board, DC-DC converter | 1 |
| Fasteners | M3 screws with heat-set inserts, M4 × 12 DIN 912 | as required |

Printed or moulded parts: separator screws, ring gears, jaws and guides, arc frames, motor towers and clamps (POM / PETG); clear drop sleeves and lid tubes (PETG); tray.

## Status

Engineering design and motion study complete: CAD model, kinematics and interference check. The repository contains renders and animation only. CAD files are not published.

---

Mechanical engineering & product development — Oleg Gridin / GEC Engineering
