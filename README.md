# Ilanga Health Informatics: my module notebooks

These are my completed notebooks for the **BioCollaborator Health Informatics Programme** (Modules 01–16). The programme is set at the fictional Nqaba Health Informatics, which supports Ilanga District through its move from paper registers to e-Impilo.

**All data is synthetic.** The course package generates it, so this repo contains no real patient information.

## Modules

| Phase | Module | Topic | Ticket |
|---|---|---|---|
| 1 · Onboarding | M01 | The SA health data landscape | NQ-001 |
| | M02 | Python & pandas: PHC headcount | NQ-002 |
| | M03 | Synthetic data done right | NQ-003 |
| | M04 | POPIA, governance & de-identification | NQ-004 |
| 2 · Data engineering | M05 | Data quality & patient matching | NQ-005 |
| | M06 | Clinical terminologies | NQ-006 |
| | M07 | Interoperability: HL7 v2 & FHIR | NQ-007 |
| | M08 | SQL pipelines & a district warehouse | NQ-008 |
| 3 · Analytics | M09 | Routine indicators & the HIV cascade | NQ-009 |
| | M10 | Epidemiology & biostatistics | NQ-010 |
| | M11 | Dashboards & geospatial access | NQ-011 |
| | M12 | Laboratory informatics & turnaround times | NQ-012 |
| 4 · Advanced | M13 | Knowledge graphs | NQ-013 |
| | M14 | Machine learning for LTFU & fairness | NQ-014 |
| | M15 | NLP & multilingual GenAI | NQ-015 |
| | M16 | Capstone: e-Impilo readiness | NQ-016 |

## Running the notebooks

Open any notebook in Google Colab and run the first **SETUP** cell. It clones the course's `ilanga` package from the [official course repository](https://github.com/BioCollaborator/ilanga-health-informatics) and puts it on the path, so you don't need to install anything.

To run them locally:

```bash
git clone https://github.com/BioCollaborator/ilanga-health-informatics.git
pip install -r requirements.txt
```

Then open the notebooks in VS Code or Jupyter.

## Credit & licence

The course content belongs to the **BioCollaborator Health Informatics Programme** © 2026 Thembelihle Gumede / BioCollaborator: https://github.com/BioCollaborator/ilanga-health-informatics

The notebooks here are adaptations of that course content, so they're shared under the same licence, **CC BY-NC-SA 4.0** (https://creativecommons.org/licenses/by-nc-sa/4.0/). The `ilanga` package isn't included in this repo. It's MIT-licensed and lives in the course repository.

Completed by **Eva Tsatsi**.
