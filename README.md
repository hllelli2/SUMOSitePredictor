# SUMO Site Predictor


## TODO:

1. Extracts protein sequence from PDB / mmCIF file
2. Calls numerical feature calculators (python libraries) from protein sequence
3. Calls dssp to get secondary structure coordinates from pdb file, and calculate distance of lysines from sheets and helices
4. Calls metapredict3
5. Runs Random Forest model (python) from features from above tools to output prediction of SUMOylation status for each lysine
6. Solvent accesibilty score calculator?

## What I need 

Scripts from Shireen to get started on this.

### Development setup

Before we start developing, make sure you have the following tools installed:

Prerequisites:
- pipx

pipx is a tool to help you install and run Python applications in isolated environments. It is all we need to install the rest of the development tools.

1. Install pipx if you haven't already. You can find instructions [here](https://pipxproject.github.io/pipx/installation/).

2. Use pipx to install nox, uv (Universal Versioner), and pre-commit:
Note: The `[pbs]` extra for nox includes additional plugins, allowing it to download Python.

```bash
pipx install nox[pbs] uv pre-commit
```

3. Now, we can use nox to set up our development environment. Run the following commands in your terminal:

```bash
 nox -s install 
```

This command will create a virtual environment and install all the development dependencies specified in the `pyproject.toml` file. Populate the pyproject.toml file with your desired dependencies before running this command. *Note: You can run this command multiple times to ensure all dependencies are installed correctly.*

```bash

nox -s chores 
```

This command will run various code quality and formatting tools to ensure your code adheres to best practices.

```bash
 nox -s tests 
```


4. (Optional) (But recommended) Set up pre-commit hooks to automatically run code quality checks before each commit:

```bash
 pre-commit install 
```

This command will install the pre-commit hooks defined in the `.pre-commit-config.yaml` file. This helps maintain code quality by running checks before each commit.

```bash
uv run python ./path/to/myscript.py
```

   



