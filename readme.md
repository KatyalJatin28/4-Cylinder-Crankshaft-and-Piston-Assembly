# 4-Cylinder Engine: Crankshaft and Piston Assembly and Connecting Rod FEA

A SOLIDWORKS model of a 4-cylinder crankshaft and piston assembly, extended with a hand-calculated load case and a linear static FEA of the connecting rod.

![Assembly](assembly.png)

## 1. Model and assembly

- 6 unique parts: crankshaft, connecting rod, rod cap, piston, piston pin, piston ring.
- Assembled with concentric, coincident and distance mates.

## 2. Design inputs

| Input | Value | Source |
|---|---|---|
| Bore | 79 mm | drawing |
| Stroke | 88 mm (crank radius r = 44 mm) | Measured in the model (drawing) |
| Rod length (centre to centre) | 201.2 mm | drawing |
| Peak cylinder pressure | 7 MPa | Assumed, typical petrol engine |
| Design speed for inertial load | 6000 RPM | Assumed, typical redline |

Piston group masses, taken from SOLIDWORKS Mass Properties after assigning materials:

| Part | Mass | Material |
|---|---|---|
| Piston | 368.83 g | Aluminium alloy |
| Piston pin | 570.71 g | Plain carbon steel |
| Piston ring (x3 per piston) | 25.92 g each | Plain carbon steel |
| Piston group total | 1,017.3 g | |

## 3. Load calculations

**Compression (gas force at peak pressure)**

- Piston area = π/4 × 79² = 4,901.7 mm² (about 4,902 mm²)
- F = 7 MPa × 4,901.7 mm² = 34,312 N, about 34.3 kN

**Tension (inertial force at TDC on the exhaust stroke)**

- ω = 6000 × 2π / 60 = 628.3 rad/s
- F = m · r · ω² · (1 + r/l) = 1.0173 × 0.044 × 628.3² × (1 + 44/201.2) = 21,535 N, about 21.5 kN

**Engine displacement**

- π/4 × 79² × 88 × 4 cylinders = 1,725,388 mm³, about 1.73 L

## 4. FEA: connecting rod

**Setup (SOLIDWORKS SimulationXpress, linear static)**

- Material: Alloy Steel, yield strength 620 MPa
- Fixture: big-end bore faces fixed
- Load: force on the small-end bore, applied as a single direction along the rod axis
- Compression: 34,311.7 N toward the big end. Tension: 21,535.8 N in the opposite direction

**Results (original design)**

| | Compression (34.3 kN) | Tension (21.5 kN) |
|---|---|---|
| Peak von Mises stress | 406.8 MPa | 255.3 MPa |
| Minimum factor of safety | 1.525 | 2.430 |
| Maximum displacement | 0.148 mm | 0.093 mm |
| Location of minimum FOS | Shank-to-small-end transition | Same region |

- Compression governs.
- Stress scales with load (406.8 / 255.3 = 1.593 and 34,311.7 / 21,535.8 = 1.593).
- Plotting FOS below 2 shows a small region at the shank-to-small-end transition and almost the whole rod above 2. This is a local hot spot and not a rod-wide weakness.

![Compression stress](compression_stress.png)
![Compression FOS](compression_fos.png)
![Tension stress](tension_stress.png)
![Tension FOS](tension_fos.png)

## 5. Design-change study

I used the SimulationXpress design study to vary one sketch dimension of the rod (D6@Sketch1, the dimension controlling the shank-to-small-end transition region, which is where the FEA hot spot appeared).

| D6 (mm) | Minimum FOS (compression) | Rod mass | Mass vs 20 mm |
|---|---|---|---|
| 20 (original) | 1.525 | 1.021 kg | n/a |
| 30 | 1.947 | 1.232 kg | +20.6% |
| 40 | 2.931 | 1.461 kg | +43.1% |

**Interpretation:** FOS rises steeply as the transition region is enlarged, but so does mass. Extra rod mass increases reciprocating inertia, so this is a trade-off and not a clear improvement. Only three values were simulated (20, 30 and 40 mm). The 30 mm design falls just short of FOS 2 (1.947).

## 6. Assumptions and limitations

- Peak pressure (7 MPa) and design speed (6000 RPM) are assumed, not measured.
- The load is applied as a simplified force on the whole small-end bore face, and not as a contact load on the loaded half only.
- The big end is fixed, with no bolt preload and no bearing clearance.
- SimulationXpress has no buckling or fatigue analysis. Both are the main real-world rod failure modes.
- Only three values of the design variable were simulated, so the exact value that reaches FOS 2 was not determined.
- Peak stress near loads and constraints can be affected by singularities. A formal mesh convergence study was not completed.