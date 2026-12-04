# RDMO - Research Data Management Organiser

[![Latest release](https://img.shields.io/pypi/v/rdmo.svg?style=flat)](https://pypi.python.org/pypi/rdmo/)
[![License](https://img.shields.io/github/license/rdmorganiser/rdmo?style=flat)](https://github.com/rdmorganiser/rdmo/blob/master/LICENSE)
[![Documentation status](https://readthedocs.org/projects/rdmo/badge/?version=latest)](http://rdmo.readthedocs.io/en/latest/?badge=latest)

RDMO is a tool to support the systematic planning, organisation and implementation of the data management throughout the course of a research project. 

RDMO enables researchers to create and maintain interactive, machine-actionable data management plans (DMPs) by answering structured questionnaires (catalogs).

RDMO was originally developed within a project funded by the German Research Foundation (DFG) between 2015 and 2020. Today, the software is maintained and further developed by an active community under the umbrella of the non-profit RDMO association ([Research Data Management Organiser e.V.](https://rdmo.org/)).

## English documentation

### Setup

First install requirements (e.g. `sphinx`):

```bash
python -m pip install -r requirements.txt
```

Then, the HTML files can be created using:

```bash
make html
```

A live server, which auto-updates itself after a file is saved, can be started using:

```bash
make live
```

The documentation is then available on http://localhost:8001.
