# Annotation Productivity Calculator

A small command-line Python utility for estimating annotation throughput, comparing progress against a configurable shift target, and displaying a simple productivity and quality summary.

This project began as a practical exercise in translating an annotation-workflow problem into a working program. It is intentionally presented as an early, single-file utility—not as a production workforce-management or quality-assurance platform.

## Current capabilities

The current implementation:

- Accepts an annotator name, completed label count, hours worked, and self-reported accuracy percentage.
- Calculates labels per hour and average seconds per label.
- Estimates output over a configured shift length.
- Calculates labels remaining to a daily target.
- Estimates the pace required during the remaining shift.
- Displays a simple productivity category and quality-target status.

## How the calculations work

The current defaults are defined near the top of `annotation_productivity_calculator.py`:

| Setting | Default |
|---|---:|
| Shift length | 8 hours |
| Daily label target | 11,500 labels |
| Excellent productivity threshold | 1,500 labels/hour |
| Good productivity threshold | 1,250 labels/hour |
| Average productivity threshold | 1,000 labels/hour |
| Quality threshold | 98% |

These are configurable example assumptions, not universal industry standards. Adapt them to the actual task, annotation type, client requirements, and quality policy before using the results operationally.

## Requirements

- Python 3.10 or later (the current script uses only the Python standard library; no third-party packages are required).

## Run locally

Clone the repository:

```bash
git clone https://github.com/bryte-dev-glitch/Annotation-Productivity-Calculator.git
cd Annotation-Productivity-Calculator
```

Run the program:

```bash
python3 annotation_productivity_calculator.py
```

Enter the requested values when prompted.

## Input expectations

- Name: text.
- Labels completed: a positive whole number.
- Hours worked: a number greater than zero and no more than the configured shift length.
- Accuracy: a percentage from 0 to 100.

The current version checks these value ranges after parsing. It does not yet provide friendly recovery for malformed numeric input (for example, entering text where a number is expected).

## Current limitations

- Command-line interface only; no graphical or web interface.
- Uses fixed, manually configured thresholds.
- Assumes a single shift and a single aggregate label count.
- Accuracy is entered by the user; the program does not independently verify annotation quality.
- Does not store history, manage multiple annotators, or connect to annotation platforms.
- Automated tests and continuous integration are not yet included in this repository.
- It is an estimation aid, not a source of employment, performance-management, or quality-compliance decisions.

The script currently processes entered values in memory and does not include network calls or data persistence.

## Possible future improvements

These are ideas, not implemented features:

- Add automated tests for calculations and boundary conditions.
- Separate calculation logic from interactive input/output.
- Handle invalid input gracefully.
- Move configuration into a documented configuration file or command-line options.
- Add CSV import/export and historical reporting, with appropriate privacy safeguards.
- Add a small web interface only if user needs justify the added complexity.

## Engineering approach

The project will be improved incrementally, with emphasis on correctness, clear assumptions, testable calculations, and honest documentation of limitations.

## License

No license has been added yet. Until a license is selected and committed, do not assume that this repository grants permission to reuse, modify, or redistribute its code.
