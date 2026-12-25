# Python Deep Dive

![Python Deep Dive — Milton Valle Lora](assets/python-deep-dive.png)

**[Milton Valle Lora](https://github.com/MiltonValleL)** · Python 3 · Jupyter · Spanish-language labs · [GPL v3](LICENSE)

How does a small change in Python syntax affect the data a program produces? This repository explores that question through experiments, independent exercises and applications in data science and machine learning engineering.

**[Start with the basics review](01-functional-programming/02-a-quick-refresher/README.md)** · [First lab](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/README.md) · [Método de estudio](docs/METODOLOGIA.md)

## Course map

| Part | Guiding question | Available here |
|---|---|---|
| [01 · Functional Programming](01-functional-programming/README.md) | Can a function format measurements without changing its input? | Review guide and first four notebooks |
| [02 · Iterators & Generators](02-iterators-and-generators/README.md) | How can a file be processed one record at a time? | Study plan |
| [03 · Dictionaries, Sets & JSON](03-dictionaries-sets-and-json/README.md) | How can we identify duplicate events and preserve their structure in JSON? | Study plan |
| [04 · Object-Oriented Programming](04-object-oriented-programming/README.md) | What behavior belongs to a measurement object? | Study plan |

## First experiment

A line break in a Python expression can disappear. The same line break inside a string can become part of a report. [Predict the difference](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/02-multi-line-extended.ipynb) and [test a voltage report](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/04-multi-line-applications.ipynb) with simulated measurements.

| Notebook | Task |
|---|---|
| [01 · Español](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/01-multi-line-es.ipynb) | Follow the adapted examples and compare them with the linked source. |
| [02 · Extended](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/02-multi-line-extended.ipynb) | Predict the output, run the experiment and explain what changed. |
| [03 · Practice](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/03-multi-line-practice.ipynb) | Solve the exercises before opening the suggested answers. |
| [04 · Applications](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/04-multi-line-applications.ipynb) | Write a report, check edge cases and explain a design decision. |

## Run locally

Clone [this repository](https://github.com/MiltonValleL/python-deep-dive) and open the project folder. With a Python 3 environment selected, open any notebook in VS Code with Jupyter support. Alternatively, from the project root run the following commands.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Select the Python kernel and run cells from the top. The first four notebooks use the standard library and simulated data. Each runs independently.

## From practice to teaching

For **Data Science by Doing**, each candidate tutorial starts with a question, a live experiment and a test viewers can reproduce. [First tutorial outline](docs/TUTORIAL.md) · [Progress log](docs/PROGRESO.md)

## Sources and license

This independent study project follows [Dr. Fred Baptiste’s Python 3 Deep Dive series](https://github.com/fbaptiste/python-deepdive). The Spanish adaptation credits its source and records its changes. The other three pilot notebooks use new examples. [Source inventory](docs/FUENTES.md) · [GNU GPL v3](LICENSE).

Course videos and paid lecture materials are excluded. This project is independent of Udemy and the instructor.
