# Analyze

## Description

**Analyze** is a Python project designed to process and analyze data originally provided in Excel format. The project includes a Python script `execute.py` which reads the dataset, performs predefined analyses, and outputs the results as a JSON file. The dataset `data.xlsx` has been converted and committed as `data.csv` for easier handling and compatibility. The project is structured to run with Python 3.11+ and Pandas version 2.3.

A continuous integration (CI) workflow using GitHub Actions is set up to:

- Run linting checks with `ruff`
- Execute the analysis script and generate `result.json`
- Publish the generated results via GitHub Pages

Note that `result.json` is not committed to the repository; it is created dynamically during CI runs.

## Features

- Compatible with Python 3.11+ and Pandas 2.3
- Reads data from `data.csv` (converted from the original Excel file)
- Executes data analysis with a single command
- CI pipeline that ensures code quality with `ruff`
- Automatically generates and publishes results through GitHub Pages upon each push

## Usage

1. **Cloning the repository:**

bash
git clone https://github.com/yourusername/analyze.git
cd analyze


2. **Set up a Python environment (recommended):**

bash
python3.11 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install pandas==2.3 ruff


3. **Run the analysis script locally:**

bash
python execute.py > result.json


*Note:* `result.json` is generated locally but typically produced in the CI environment and published automatically.

4. **CI Workflow:**

- On every push, GitHub Actions runs `ruff` linter, executes the script, and publishes the fresh `result.json` on GitHub Pages.
- The workflow is defined in `.github/workflows/ci.yml`.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.