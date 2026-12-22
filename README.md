# ScenarioMIP Explorer Workflow

Copyright 2022-2026 IIASA

[![Code style: ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/charliermarsh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

## Overview

This workflow repository has the definitions and workflow script for the
CMIP7/ScenarioMIP project. Visit https://scenariomip.apps.ece.iiasa.ac.at
for more information.

The repository structure is using the database infrastructure developed
by the IIASA Scenario Services & Scientific Software team.
Read more at https://docs.ece.iiasa.ac.at!

> [!TIP]
> For *users not comfortable working with GitHub repositories and yaml files*,
> the definitions for this project are available for download as an xlsx spreadsheet
> at http://files.ece.iiasa.ac.at/idesignres/idesignres-template.xlsx.

> [!IMPORTANT]
> This workflow repository uses definitions and region mappings from the
> [common-definitions](https://github.com/IAMconsortium/common-definitions) repository.  
> Check out [nomenclature.yaml](nomenclature.yaml) for the specific configuration.

## Workflow

The module `workflow.py` has a function `main(df: pyam.IamDataFrame) -> pyam.IamDataFrame:`.

Per default, this function takes an **IamDataFrame** and returns it without
modifications. [Read the docs](https://pyam-iamc.readthedocs.io) for more information
about the **pyam** package for scenario analysis and data visualization.

**Important**: Do not change the name of the module `workflow.py` or the function `main`
as they are called like this by the Job Execution Service. Details can be found
[here](https://wiki.ece.iiasa.ac.at/wiki/index.php/Scenario_Explorer/Setup#Job_Execution_Service).
