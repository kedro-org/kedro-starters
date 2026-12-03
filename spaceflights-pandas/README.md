# The `spaceflights-pandas` Kedro starter

## Overview

This is a completed version of the [spaceflights tutorial project](https://docs.kedro.org/en/stable/tutorial/spaceflights_tutorial.html) described in the [online Kedro documentation](https://docs.kedro.org), including the data required to run the project. 

To create a project based on this starter, [install uv](https://docs.astral.sh/uv/getting-started/installation/) and run:

```bash
uvx kedro new --starter=spaceflights-pandas
```

After the project is created, navigate to the newly created project directory:

```bash
cd <my-project-name>  # change directory 
```

Install the required dependencies:

```bash
uv sync
```

Now you can run the project:

```bash
uv run kedro run
```

To visualise the default pipeline, run:
```bash
uv run kedro viz run
```

This will open the default browser and display the following pipeline visualisation:

![](./images/pipeline_visualisation_with_layers.png)

