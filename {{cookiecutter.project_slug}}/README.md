# {{ cookiecutter.project_name }}

{{ cookiecutter.description }}

## Development

Install Python 3.14 and [Poetry](https://python-poetry.org/docs/#installation).
To install the Poetry version used by this template with pipx, run
`pipx install poetry==2.5.2`.

From the project directory, create the environment and install the dependencies.

```sh
poetry env use 3.14
poetry sync
{% if cookiecutter.init_git | lower != 'y' -%}
git init
git add .
{% endif -%}
poetry run pre-commit install
poetry run pre-commit run --all-files
```

Commit the generated `poetry.lock` with `pyproject.toml`. Once you have tests in
`tests/`, run them with `poetry run pytest`.
{% if cookiecutter.use_argparse | lower == 'y' %}
## Run locally

```sh
poetry run python -m {{ cookiecutter.project_slug }} filename --count 10 --verbose
```
{% endif %}
## Debug in VS Code

Install the Python and Python Debugger extensions. Use **Python: Select
Interpreter** to select the environment shown by
`poetry env info --executable`. Choose **Python: Current File**{% if cookiecutter.use_argparse | lower == 'y' %} or **Python:
Module**{% endif %} under **Run and Debug**, then press **F5**. Use **Debug Test** in
the Testing view to step through pytest tests.

