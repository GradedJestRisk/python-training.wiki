# Packaging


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
