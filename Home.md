# Python-training7

https://docs.python-guide.org/starting/install3/linux/#install3-linux

## Setup

### SDK manager (pyenv)

Install SDK manager [pyenv](https://github.com/pyenv/pyenv)

[Add build dependencies](https://github.com/pyenv/pyenv?tab=readme-ov-file#d-install-python-build-dependencies)

### Install latest python version

Install latest version:
- [get version number](https://www.python.org/downloads/), eg `3.13` on december 2024
- `pyenv install $VERSION, eg. `pyenv install 3.13`

### Use version

Set `pyenv local $VERSION`

Check `python --version`

### Install pyenv

https://docs.python-guide.org/dev/virtualenvs/#virtualenvironments-ref

> Pipenv is a dependency manager for Python projects. If you’re familiar with Node.js’ npm or Ruby’s bundler, it is similar in spirit to those tools. 

> While pip can install Python packages, Pipenv is recommended as it’s a higher-level tool that simplifies dependency management for common use cases.

```shell
pip install --user pipenv
```


## Create project

### Create directory

```shell
mkdir $DIRECTORY
cd $DIRECTORY
```

### Add libraries (with pipenv)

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

Add test reporter
```
pipenv install pytest-spec
```

https://pypi.org/project/pytest-spec/

## Another way


### pipx

> pip is a general Python package installer. 

> It can be used to install libraries or cli applications with entrypoints.

> pipx is a specialized package installer. 

> It can only be used to install packages with cli entrypoints.

> pipx and pip both install packages from PyPI (or locally)

> pipx relies on pip (and venv)

> pipx replaces a subset of pip's functionality; it lets you install cli applications but NOT libraries that you import in your code.

[pipx](https://github.com/pypa/pipx?tab=readme-ov-file#on-linux)

```shell
pipx --version
```

Configure autocomplete
``` shell
pipx completions
```

### pip

Upgrade pip
```shell
pip install --upgrade pip
```



### Virtual env (using pipx)

Install [virtual env](https://virtualenv.pypa.io/en/latest/installation.html)

```shell
pipx install virtualenv
virtualenv --version
```

### Create a virtual env

To create a virtual env in $DIRECTORY  (will create 
```shell
virtualenv $DIRECTORY
cd $DIRECTORY
source ./bin/activate
which python3
```

You'll get
```shell
$DIRECTORY/bin/python3
```

### Add libraries (with pip)

https://packaging.python.org/en/latest/tutorials/installing-packages/
