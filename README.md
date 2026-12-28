# CodeWorld

A Windows workspace with Python, C, and HTML/CSS examples, configured to run standalone C, C++, and JavaScript files.

## Open in VS Code

Open `Code World.code-workspace` (or the equivalent `CODES.code-workspace`). The workspace uses the repository root as its only folder so tasks and the Python virtual environment resolve consistently without duplicate file trees.

The recommended VS Code extensions provide Python support, Pylance, Black formatting, C/C++ debugging, Live Server for HTML, and SQLTools with a MySQL driver.

## Python

The project uses a local virtual environment. Create it and install the dependencies from PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

In VS Code, choose **Tasks: Run Task** to run the current Python file, run tests, format, or lint. Python files use Black on save. Press **F5** to debug the current Python file.

## C and C++

GCC and G++ must be on `PATH` (the MSYS2 UCRT64 compiler directory is `C:\msys64\ucrt64\bin`). In VS Code, choose **Tasks: Run Task** and select the C or C++ build/run task. The run tasks compile the active file first. Build outputs go under the ignored `.build/` folder, preserving existing executables and keeping source directories clean.

Choose the matching C or C++ debug configuration under **Run and Debug** and press **F5** to build and start debugging.

## Node.js

Node.js must be available on `PATH`. Use **Node.js: Run Current File** to run the active JavaScript file, or press **F5** and choose **Node.js: Debug Current File**.

## HTML and CSS

Open an HTML file and select **Go Live** in the VS Code status bar to preview it in a browser. HTML and CSS do not require a separate build step.

## Notes

- Python dependencies are listed in `requirements.txt`; project and test settings are in `pyproject.toml`.
- The Python test task runs `pytest` from the repository root. Add tests matching `test_*.py` or `*_test.py` under `Python/`; there are no tests in the current checkout.
- The C and C++ tasks require the installed MinGW-w64 toolchain. Restart VS Code after changing PATH so newly opened terminals inherit it.

## MySQL

The workspace recommends SQLTools and its MySQL/MariaDB driver. If VS Code does
not prompt to install them, open Extensions and install the recommended
extensions.

Start the MySQL service, then use the SQLTools database icon to add a MySQL
connection with host `127.0.0.1`, port `3306`, and the username/password you
configured for your server. Keep passwords in the extension's connection prompt;
do not commit them to workspace settings or source files. Open a `.sql` file and
use SQLTools to run the selected query.

Alternatively, run **MySQL: Connect to Local Server** from **Tasks: Run Task**.
The MySQL command-line client prompts for the `root` password in the terminal.
Change the task's `--user=root` argument if your MySQL account uses another
username. The task requires the MySQL client to be available on `PATH`.

Python projects can connect with `mysql-connector-python`, included in
`requirements.txt`. Install or update the project dependencies with:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```
