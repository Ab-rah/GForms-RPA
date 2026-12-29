# Google Forms Automation with Selenium

A Python/Selenium learning script that opens a specific Google Form in Chrome, clicks through a fixed set of multiple-choice answers using XPath selectors, submits the form, and repeats the cycle a set number of times via the "submit another response" link.

> **Status:** Early RPA learning experiment (2024), tied to one particular form's layout. Kept as a record of Selenium practice — not a general-purpose form tool.
>
> **Responsible use:** Only automate forms you own or have permission to test. Repeated automated submissions can distort survey results and may violate the form owner's or Google's terms.

[Project guide and source map](./project.md)

## Implementation notes

Selectors identify positions on a specific form. Reordering questions can silently change which answers a click represents. Verify the mapping on a controlled copy with repetition disabled.

[Inspect GForms.py](./GForms.py)

## How it works

![GForms-RPA — How it works](docs/diagrams/readme-1.png)

[Open full-size diagram](docs/diagrams/readme-1.png) · [Mermaid source](docs/diagrams/readme-1.mmd)

## Suggested offline review

![GForms-RPA — Suggested offline review](docs/diagrams/readme-2.png)

[Open full-size diagram](docs/diagrams/readme-2.png) · [Mermaid source](docs/diagrams/readme-2.mmd)

**Suggested check** — Use only a form you control. Check one response manually with repetition disabled. Reordering two questions should trigger a selector review before any further submissions.

## What it demonstrates

- Driving Chrome with Selenium WebDriver, with ChromeDriver installed automatically by `webdriver_manager`
- Explicit waits (`WebDriverWait` + `expected_conditions`) instead of relying only on fixed sleeps
- Locating form controls by XPath and clicking radio-style options
- A repeat loop with basic `try/except` error reporting and guaranteed browser cleanup in `finally`

## Tech stack

- Python 3
- Selenium WebDriver
- webdriver-manager
- Google Chrome

## Setup

```bash
pip install selenium webdriver-manager
```

There is no `requirements.txt` in the repository, so install the two packages above manually.

## Usage

1. In `GForms.py`, set the form `url` in `main()` to a form you are authorised to automate.
2. Update the XPaths in `fillForms()` to match that form's questions — the committed selectors only match the original form.
3. Adjust the iteration count in `main()` (currently 10).
4. Run:

```bash
python GForms.py
```

## Project structure

```text
.
├── GForms.py    # fillForms() answers + submits; main() loops the cycle
└── README.md
```

## Limitations

- Selectors are brittle absolute/ID-based XPaths; any change to the form breaks the script.
- Answers are hard-coded clicks — there is no data-driven input (CSV/Excel) or text-field handling.
- Fixed `time.sleep()` calls sit alongside the explicit waits.
- No headless mode, reporting, or per-submission verification beyond console prints.

## Component architecture

![GForms-RPA — Component architecture](docs/diagrams/readme-3.png)

[Open full-size diagram](docs/diagrams/readme-3.png) · [Mermaid source](docs/diagrams/readme-3.mmd)
