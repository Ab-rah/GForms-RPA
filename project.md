# GForms-RPA · Project guide

A Python/Selenium learning script that opens a specific Google Form in Chrome, clicks through a fixed set of multiple-choice answers using XPath selectors, submits the form, and repeats the cycle a set number of times via the "submit another response" link.

[Open the README](./README.md)

## How the pieces fit together

The learning script couples each answer to a specific page selector. Changing the form order can change the meaning of a click without producing a browser exception. A local copy is the safest place to verify those assumptions.

## Workflow and verification

Load a sandbox form. Check each fixed selector.

| Decision | Yes | No |
| --- | --- | --- |
| All questions match? | Review the selected answers | Stop and update the test fixture |

### Suggested check

Use only a form you control. Check one response manually with repetition disabled. Reordering two questions should trigger a selector review before any further submissions.

## Source map

| Directory | Files |
| --- | --- |
| `.` | [GForms.py](./GForms.py) |
