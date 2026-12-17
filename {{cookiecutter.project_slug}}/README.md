# {{ cookiecutter.project_name }}

{{ cookiecutter.description }}

## Development

Install Python 3.14 and [Poetry](https://python-poetry.org/docs/#installation).
To install the Poetry version used by this template with pipx, run
`pipx install poetry==2.5.2`.

From the project directory, choose how to create and activate your environment:

- **With direnv:** follow the optional setup below before installing dependencies.
- **Without direnv:** run `poetry env use 3.14` to create or select the Poetry environment.

Then install the dependencies:

```sh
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

### Optional: direnv

Install [direnv](https://direnv.net/) and enable its hook for your shell
([shell setup](https://direnv.net/docs/hook.html)). Ensure `python3.14` is
available on your PATH. Before running `poetry sync`, review the generated
`.envrc` and run:

```sh
direnv allow
```

Direnv loads `.env` if present, creates a Python 3.14 virtual environment in
`.venv` if needed, and activates it. Run `poetry sync` after activation; Poetry
uses the active virtual environment to install dependencies. When you leave the
project, direnv restores your previous environment. Create your own `.env` with
`KEY=value` entries as needed; it is ignored by Git. If changes to `.env` are not
picked up, run `direnv reload`. Keep `.envrc` in version control, without secrets.
Without direnv, continue to use `poetry run` as usual.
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

