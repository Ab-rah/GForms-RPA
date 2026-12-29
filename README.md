# Google Forms Automation with Selenium

A Python/Selenium learning script that opens a specific Google Form in Chrome, clicks through a fixed set of multiple-choice answers using XPath selectors, submits the form, and repeats the cycle a set number of times via the "submit another response" link.

> **Status:** Early RPA learning experiment (2024), tied to one particular form's layout. Kept as a record of Selenium practice — not a general-purpose form tool.
>
> **Responsible use:** Only automate forms you own or have permission to test. Repeated automated submissions can distort survey results and may violate the form owner's or Google's terms.

[Project guide and source map](./project.md)

## How it works

```mermaid
flowchart TD
    A[GForms.py] --> B[Chrome via Selenium<br/>+ webdriver-manager]
    B --> C[Open form URL]
    C --> D[Wait for & click<br/>each answer XPath]
    D --> E[Submit]
    E --> F{More<br/>iterations?}
    F -- Yes --> G[Submit another response] --> D
    F -- No --> H[Close browser]
```

## Workflow and verification

```mermaid
flowchart TD
    A(["Load a sandbox form"]) --> B["Check each fixed selector"]
    B --> C{"All questions match?"}
    C -->|Yes| D["Review the selected answers"]
    C -->|No| E["Stop and update the test fixture"]
    style A fill:#164e63,color:#fff,stroke:#0891b2
    style C fill:#fef3c7,color:#78350f,stroke:#b45309
```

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

```mermaid
flowchart TD
    A["Form script"] --> B["Selenium driver"]
    B --> C["Chrome browser"]
    C --> D["Google Forms"]
    style B fill:#164e63,color:#fff,stroke:#0891b2
```
