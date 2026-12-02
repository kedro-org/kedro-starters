# {{ cookiecutter.project_name }}

[![Powered by Kedro](https://img.shields.io/badge/powered_by-kedro-ffc900?logo=kedro)](https://kedro.org)

## Overview

This is your new Kedro project, which was generated using `kedro {{ cookiecutter.kedro_version }}`.

Take a look at the [Kedro documentation](https://docs.kedro.org/) to get started.

## Rules and guidelines

In order to get the best out of the template:

* Don't remove any lines from the `.gitignore` file we provide
* Make sure your results can be reproduced by following a [data engineering convention](https://docs.kedro.org/en/stable/faq/faq.html#what-is-data-engineering-convention)
* Don't commit data to your repository
* Don't commit any credentials or your local configuration to your repository. Keep all your credentials and local configuration in `conf/local/`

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

## How to run your Kedro pipeline

You can run your Kedro project with:

```
uv run kedro run
```

## How to test your Kedro project

Have a look at the file `tests/test_run.py` for instructions on how to write your tests. You can run your tests as follows:

```
uv run pytest
```

You can configure the coverage threshold in your project's `pyproject.toml` file under the `[tool.coverage.report]` section.

## Project dependencies

To see and update the dependency requirements for your project, edit the `dependencies` list in `pyproject.toml`, or use `uv add <package>` / `uv remove <package>`. `uv sync` creates a `uv.lock` file on first use; commit it so that environments are reproducible.

[Further information about project dependencies](https://docs.kedro.org/en/stable/kedro_project_setup/dependencies.html#project-specific-dependencies)

## How to work with Kedro and notebooks

> Note: Using `kedro jupyter` or `kedro ipython` to run your notebook provides these variables in scope: `catalog`, `context`, `pipelines` and `session`.
>
> Jupyter, JupyterLab, and IPython are already included in the project requirements by default, so once you have run `uv sync` you will not need to take any extra steps before you use them.

### Jupyter
To start a local Jupyter notebook server:

```
uv run kedro jupyter notebook
```

### JupyterLab
To start JupyterLab:

```
uv run kedro jupyter lab
```

### IPython
And if you want to run an IPython session:

```
uv run kedro ipython
```

### How to ignore notebook output cells in `git`
To automatically strip out all output cell contents before committing to `git`, you can use tools like [`nbstripout`](https://github.com/kynan/nbstripout). For example, you can add a hook in `.git/config` with `nbstripout --install`. This will run `nbstripout` before anything is committed to `git`.

> *Note:* Your output cells will be retained locally.

## Package your Kedro project

[Further information about building project documentation and packaging your project](https://docs.kedro.org/en/stable/tutorial/package_a_project.html)

## Run your project in Airflow

The easiest way to run your project in Airflow is by [installing the Astronomer CLI](https://www.astronomer.io/docs/cloud/stable/get-started/quickstart#step-4-install-the-astronomer-cli)
and follow the following instructions:

Package your project:
```shell
kedro package
```

Add a default dataset factory for the in-memory datasets:
```yaml
# conf/base/catalog.yml
"{default_dataset}":
  type: <dataset_type>
  filename: <filename>
```
For example, if you want to use `pickle` to persist datasets, you can add:
```yaml
# conf/base/catalog.yml
"{default_dataset}":
  type: pickle.PickleDataset
  filepath: data/{default_dataset}.pkl
```

Install the Kedro Airflow plugin and convert your pipeline into an Airflow dag:
```shell
pip install kedro-airflow
kedro airflow create -t dags/
```

Run your local Airflow instance through Astronomer:
```shell
astro dev start
```
