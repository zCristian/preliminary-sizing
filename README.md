# Preliminary Sizing

A C++17 and Qt 6 desktop application that estimates the takeoff gross weight of fixed-wing aircraft from a user-defined mission. It supports jet and propeller propulsion and nine aircraft classes, from sailplanes to business jets.

<img src="assets/screenshot.png" alt="Preliminary Sizing window with the Cessna 172S case" width="480">

## How it works

Each mission segment returns a weight fraction. The product of all fractions gives the final mission fraction, $W_N/W_0$. The empty weight fraction comes from a regression for the selected aircraft class, with coefficients from Gudmundsson [1]:

$$\frac{W_e}{W_0} = A + B \ln W_0$$

The application then solves for the gross weight $W_0$ with the Newton-Raphson method:

$$\frac{W_e}{W_0} + \frac{W_{crew} + W_{payload}}{W_0} - \frac{W_N}{W_0} = 0$$

| Segment | Model |
| --- | --- |
| Taxi and takeoff | Fuel burned at idle and at maximum power |
| Climb, descent | Fuel burned from altitude change, vertical speed and power or thrust ratio |
| Cruise | Breguet range equation (jet or propeller) |
| Reserve | Breguet endurance equation (jet or propeller) |
| Landing and shutdown | Fraction set by the user, from 0.99 to 1.00 |

The results are the gross, empty and fuel weights, the mission fraction and the solver residual.

## Build and run

Requirements: a C++17 compiler, CMake 3.16 or later, and Qt 6 (Widgets). On Ubuntu:

```bash
sudo apt install build-essential cmake qt6-base-dev
```

```bash
git clone https://github.com/zCristian/preliminary-sizing.git
cd preliminary-sizing
cmake -S . -B build
cmake --build build
./build/PreliminarySizing
```

## Usage

1. Select the aircraft class and the propulsion type.
2. Enter payload, crew weight and an initial guess for the gross weight, in lbf.
3. Fill in the mission segments. Fields that do not apply to the selected propulsion type are disabled.
4. Click **Calculate**.

| Input | Propeller | Jet |
| --- | --- | --- |
| Specific fuel consumption (SFC) | lb/(hp·h) | lb/(lbf·h) |
| Idle, max, climb and descent ratios | Power-to-weight, hp/lbf | Thrust-to-weight, lbf/lbf |

## Validation: Cessna 172S

The screenshot shows this case. Takeoff weight, empty weight, usable fuel, range, reserve and speed come from the 172S handbook [2]. Payload and crew are the weight left after empty weight and full fuel.

| | Handbook | Estimate | Difference |
| --- | --- | --- | --- |
| Gross weight | 2550 lbf | 2298 lbf | -9.9% |
| Empty weight | 1663 lbf | 1439 lbf | -13.5% |
| Fuel weight | 318 lbf | 290 lbf | -8.9% |

Lift-to-drag ratio (9), SFC (0.45), propeller efficiency (0.8), average climb and descent rates, and power ratios are assumed values. Changing the lift-to-drag ratio by ±1 moves the gross weight error between -5.6% and -13.1%.

Most of the difference comes from the empty weight regression: it gives $W_e/W_0 = 0.626$, while the real aircraft has 0.652.

## Design

The calculation core is separate from the graphical interface, so it can be reused in tests or other programs.

- `Mission` owns its segments through `std::unique_ptr<MissionSegment>` and calls them polymorphically.
- `MissionSegment` is the abstract base class. To add a segment type, derive from it and implement `getName()` and `weightFraction()`.
- `WeightEstimator` runs the Newton-Raphson solver and reports invalid input or failure to converge through exceptions.
- `AircraftClass` stores the regression coefficients of each class.
- `MainWindow` reads the inputs, builds the mission and shows the results.

```text
MissionSegment
├── TaxiTakeoffSegment
├── ClimbSegment
├── DescentSegment
├── LandingSegment
├── CruiseRangeSegment
│   ├── JetCruiseRangeSegment
│   └── PropellerCruiseRangeSegment
└── ReserveCruiseSegment
    ├── JetReserveCruiseSegment
    └── PropellerReserveCruiseSegment
```

The full class diagram, in PlantUML, is in [`docs/uml/preliminary_sizing_uml.puml`](docs/uml/preliminary_sizing_uml.puml).

## Limitations

- The results are first estimates for early design studies. They do not replace detailed performance, stability or structural analysis.
- The gross weight is sensitive to the empty weight regression, so aircraft that differ from their class average can have much larger errors than the case above.
- The interface uses a fixed sequence of six segments.

## Reference

[1] S. Gudmundsson, *General Aviation Aircraft Design: Applied Methods and Procedures*. Butterworth-Heinemann.

[2] Cessna Aircraft Company, *Model 172S Pilot's Operating Handbook*, Revision 5, 2004.

## Author

Cristian Martins Vieira, Aerospace Engineering student at the Federal University of Santa Catarina (UFSC), Brazil. Developed for the Programming III course.
