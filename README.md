# ezProbs

A framework to visualize problems for students and show the influence of
selected variables on the results.

Each problem is a web page with a description, parameters which can be changed
using sliders, a plot and the calculated solution. ezProbs is built with
[Flask](https://flask.palletsprojects.com/),
[Matplotlib](https://matplotlib.org/) and [MathJax](https://www.mathjax.org/).

## Included problems

- **Hydraulics**
  - Flow Regime Transition: free surface flow with a transition between flow
    regimes
  - Pressure Pipe: discharge, energy line and pressure line of a pipe with
    three sections of configurable diameter
- **Mathematics**
  - XY Problem: a linear function with configurable inclination and offset,
    which also serves as a minimal example for new problems

## Installation

Using a virtual environment:

```shell
python3 -m venv .venv
source .venv/bin/activate
pip install flask numpy scipy matplotlib svgwrite
```

Or using the system packages on Debian:

```shell
apt install python3-flask python3-numpy python3-scipy python3-matplotlib python3-svgwrite
```

## Start development server

Run the following command from the root of the repository (`config.ini` is read
from the current working directory):

```shell
flask --app ezprobs run --debug
```

For Flask versions older than 2.3:

```shell
export FLASK_APP=ezprobs
export FLASK_ENV=development
flask run
```

The application is then available at <http://localhost:5000/>.

## Configuration

The application is configured in `config.ini`:

| Section       | Option             | Description                                          |
| ------------- | ------------------ | ---------------------------------------------------- |
| `server`      | `secret_key`       | Key used to sign the session cookies. **Change it before deploying.** |
| `application` | `submit_on_change` | Recalculate as soon as a parameter slider is changed |

## Project structure

```
ezprobs/
├── __init__.py      # app setup, registration of problems and menu entries
├── problems/        # one Flask blueprint per problem
├── templates/       # Jinja templates, problem pages are in templates/problems/
├── static/          # CSS, JavaScript and images
├── geometry.py      # geometric helper functions
├── hydraulics.py    # hydraulic calculations
└── units.py         # units and physical constants
doc/guide/           # developer guide (LaTeX sources and PDF)
```

## Adding a new problem

1. Create a template in `ezprobs/templates/problems/`
2. Create a blueprint in `ezprobs/problems/`
3. Register the blueprint in `ezprobs/__init__.py`
4. Add a menu entry to `app.config["problems"]` in `ezprobs/__init__.py`

A detailed walkthrough with code examples can be found in the
[guide](doc/guide/guide.pdf).

## License

[MIT](LICENSE)
