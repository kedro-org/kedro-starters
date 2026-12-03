# {{ cookiecutter.project_name }}

[![Powered by Kedro](https://img.shields.io/badge/powered_by-kedro-ffc900?logo=kedro)](https://kedro.org)

## Overview

This is your new Kedro project, which was generated using `kedro {{ cookiecutter.kedro_version }}`.
The project is generated based on the `support-agent-langgraph` starter and provides a fully working reference architecture you can adapt for any multi-agent LLM workflow.
It demonstrates how to combine `LangGraph` and `Kedro` to build robust, production-ready agentic workflows.

Take a look at the [Kedro documentation](https://docs.kedro.org) and [STARTER_GUIDE.md](STARTER_GUIDE.md) to get started.

> ⚠️ **Warning**
>  
> This starter is experimental and may change in future Kedro releases.

## Rules and guidelines

In order to get the best out of the template:

- Don't remove any lines from the `.gitignore` file we provide
- Make sure your results can be reproduced by following a [data engineering convention](https://docs.kedro.org/en/stable/faq/faq.html#what-is-data-engineering-convention)
- Don't commit data to your repository
- Don't commit any credentials or your local configuration to your repository. Keep all your credentials and local configuration in `conf/local/`
- Don't inline your prompts into code — keep them separately, for example, in `/data/prompts/`
- Keep workflows observable — always trace agent outputs and track prompt changes with Langfuse, Opik or other tools

## How to install dependencies

Project dependencies are declared in the `[project].dependencies` section of `pyproject.toml`.

To create a virtual environment and install them with [uv](https://docs.astral.sh/uv/), run:

```sh
uv sync
```

To add a new dependency, run `uv add <package>`.

If you prefer `pip`, create and activate a virtual environment, then install the project with:

```sh
pip install -e .
```

## How to initialize demo data:

Run the following script to create a SQLite DB with example users, synthetic claims and knowledge base entries:

```sh
uv run python create_db_and_data.py
```

## How to run your Kedro pipeline

You can run your Kedro project with:

```sh
uv run kedro run
```

## How to test your Kedro project

Have a look at the file `tests/test_run.py` for instructions on how to write your tests. You can run your tests as follows:

```sh
uv run pytest
```

You can configure the coverage threshold in your project's `pyproject.toml` file under the `[tool.coverage.report]` section.

## How to work with Kedro and notebooks

> Note: Using `kedro jupyter` or `kedro ipython` to run your notebook provides these variables in scope: `catalog`, `context`, `pipelines` and `session`.
>
> Jupyter, JupyterLab, and IPython are already included in the project requirements by default, so once you have run `uv sync` you will not need to take any extra steps before you use them.

### Jupyter

To start a local Jupyter notebook server:

```sh
uv run kedro jupyter notebook
```

### JupyterLab

To start JupyterLab:

```sh
uv run kedro jupyter lab
```

### IPython

And if you want to run an IPython session:

```sh
uv run kedro ipython
```

### How to ignore notebook output cells in `git`

To automatically strip out all output cell contents before committing to `git`, you can use tools like [`nbstripout`](https://github.com/kynan/nbstripout). For example, you can add a hook in `.git/config` with `nbstripout --install`. This will run `nbstripout` before anything is committed to `git`.

> _Note:_ Your output cells will be retained locally.

## Package your Kedro project

[Further information about building project documentation and packaging your project](https://docs.kedro.org/en/stable/tutorial/package_a_project.html)
