# Python Virtual Environment

The project virtual environment is `.venv` and uses Python 3.15.2.

## Create the environment

Run the command for your platform from the project root:

**Windows (PowerShell or Command Prompt):**

```powershell
py -m venv .venv
```

**macOS or Linux:**

```bash
python3 -m venv .venv
```

## Activate it

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```bat
.venv\Scripts\activate.bat
```

**macOS or Linux (bash/zsh):**

```bash
source .venv/bin/activate
```

**Git Bash on Windows:**

```bash
source .venv/Scripts/activate
```

After activation, `python` and `pip` refer to the environment. To leave it on any platform:

```text
deactivate
```

## Verify

These commands work on all platforms:

```text
python --version
python -c "import sys; print(sys.executable)"
```

The Python executable should be inside `.venv`.

## VS Code

Select the project's interpreter:

- **Windows:** `.venv\Scripts\python.exe`
- **macOS or Linux:** `.venv/bin/python`

New VS Code terminals may activate the selected environment automatically. Otherwise, run the activation command for your shell in each terminal.

## Run the Car 24 app

Hosted app: [Car 24 on Streamlit](https://mlops-vinayak.streamlit.app/)

From the project root, activate the virtual environment and run:

```bash
streamlit run ./streamlit_apps/model_app.py
```
