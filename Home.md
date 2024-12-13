# python-training

https://docs.python-guide.org/starting/install3/linux/#install3-linux

## Setup

### Install SDK manager : pyenv

Install SDK manager [pyenv](https://github.com/pyenv/pyenv)

[Add build dependencies](https://github.com/pyenv/pyenv?tab=readme-ov-file#d-install-python-build-dependencies)

### Install python version

Install latest version:
- [get version number](https://www.python.org/downloads/), eg `3.13` on december 2024
- `pyenv install $VERSION, eg. `pyenv install 3.13`

### Activate python version

Set `pyenv local $VERSION`

Check `python --version`

### Install package manager: pipenv

https://docs.python-guide.org/dev/virtualenvs/#virtualenvironments-ref

> Pipenv is a dependency manager for Python projects. If you’re familiar with Node.js’ npm or Ruby’s bundler, it is similar in spirit to those tools. 

> While pip can install Python packages, Pipenv is recommended as it’s a higher-level tool that simplifies dependency management for common use cases.

```shell
pip install --user pipenv
```


## Create project

### Create Pipfile

Create directory
```shell
mkdir $DIRECTORY
cd $DIRECTORY
```

Create `Pipfile`
```shell
pipenv install
```

Activate the virtual env
```shell
pipenv shell
```

### Add libraries

Add test framework 
```shell
pipenv install pytest
```

https://docs.pytest.org/en/stable/getting-started.html

Create test: `vi test_sample.py`
```
def func(x):
    return x + 1


def test_answer():
    assert func(3) == 5
```

Run it
```shell
pytest
```

