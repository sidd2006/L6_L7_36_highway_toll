# Highway Toll Testing

A Python testing project that explores example-based tests, statement and branch coverage, and property-based fuzzing through highway-toll calculations and input parsers.

[![Worked example of a peak-hour toll with FASTag and the ambulance exemption.](docs/preview.svg)](docs/preview.svg)

The peak surcharge applies before the FASTag discount. [Calculation](lab6/highway_toll.py) · [Run the tests](#run-the-tests) · [Coverage report](lab6/branch_coverage_screenshot.jpeg)

**Stack:** Python · pytest · coverage.py · Hypothesis

## What it demonstrates

- Toll calculations by axle count, peak-time surcharge, and FASTag discount.
- Emergency-vehicle exemptions and pass-purchase advice.
- Coverage-oriented test design for decisions and edge cases.
- Generated valid and invalid inputs for plate parsing, trip costs, and axle classes.

## Run the tests

```bash
git clone https://github.com/sidd2006/L6_L7_36_highway_toll.git
cd L6_L7_36_highway_toll
python -m pip install pytest coverage hypothesis
```

Run each lab from its own directory because both contain a module named `highway_toll.py`.

Lab 6:

```bash
cd lab6
python -m pytest test_highway_toll.py
python -m coverage run --branch -m pytest test_highway_toll.py
python -m coverage report -m
```

Lab 7, from the repository root:

```bash
cd lab7
python -m pytest test_highway_toll.py
```

Hypothesis generates examples during the Lab 7 run. Test output and coverage depend on the current source and tool versions; the screenshots record earlier runs.

## Repository guide

| Location | Purpose |
| --- | --- |
| [lab6/highway_toll.py](lab6/highway_toll.py) | Toll rules and pass advice |
| [lab6/test_highway_toll.py](lab6/test_highway_toll.py) | Example-based tests |
| [lab6/README.md](lab6/README.md) | Lab 6 instructions |
| [lab6](lab6) | Additional coverage exercises and saved screenshots |
| [lab7/highway_toll.py](lab7/highway_toll.py) | Input-parsing functions |
| [lab7/test_highway_toll.py](lab7/test_highway_toll.py) | Property-based tests |
| [Fuzz testing report](lab7/Lab_7_Fuzz_Testing_Report.pdf) | Lab 7 report |

## Context

Software-testing coursework. The two labs exercise different functions and should be evaluated independently.
