# Python-training

## Setup

### SDK manager (pyenv)

Install SDK manager [pyenv](https://github.com/pyenv/pyenv)

[Add build dependencies](https://github.com/pyenv/pyenv?tab=readme-ov-file#d-install-python-build-dependencies)

### Install latest

Install latest version:
- [get version number](https://www.python.org/downloads/), eg `3.13` on december 2024
- `pyenv install $VERSION, eg. `pyenv install 3.13`

### Use version

Set `pyenv local $VERSION`

Check `python --version`

### pipx

[pipx](https://github.com/pypa/pipx?tab=readme-ov-file#on-linux)

```shell
pipx --version
```

### Virtual env

Install [virtual env](https://virtualenv.pypa.io/en/latest/installation.html)

```shell
pipx install virtualenv
virtualenv --version
```

## Create a virtual env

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

