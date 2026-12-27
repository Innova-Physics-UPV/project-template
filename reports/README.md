# Reports

Every task that ends in a written result has one folder here.

## One folder per task

The folder is named after the task's issue: its number, a hyphen and a short name in lowercase with hyphens. The report of issue 12, "Mesh convergence of the first cavity", goes in `12-mesh-convergence/`.

```
reports/
  12-mesh-convergence/
    main.tex
    figures/
    summary.md
```

- **`main.tex`**, and any other `.tex` file: the LaTeX source, set in the team's class. Start from the team's [report template](https://github.com/Innova-Physics-UPV/report-template).
- **`figures/`**: every figure the source includes, with the script that made it when there is one.
- **`summary.md`**: what the report found, in a few lines. Direction copies it to the project's wiki when the task is done.

## What stays out

- **The compiled PDF.** It goes to the team's Drive.
- **Simulation models and raw data.** They stay on the team's workstations. The report says where.
- **Contacts, money and passwords.** This repository is public.

## The summary

Copy [`0-example/summary.md`](0-example/summary.md) into your folder and replace its content. Write it for a member who has not read the report: the result first, then the tool and its version, the inputs and the method, so that someone else can reproduce it.
