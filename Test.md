# Test

https://blog.k-nut.eu/naming-tests-in-python

## Runner

### pytest

https://docs.pytest.org/en/stable/index.html

### Configure

https://docs.pytest.org/en/stable/reference/reference.html#ini-options-ref

In `pyproject.toml`
```toml
[tool.pytest.ini_options]
testpaths = [
    "tests",
]
```

### unittest

https://docs.python.org/3/library/unittest.html

## Formatter


### pytest-rspec

with unittest ?
https://github.com/pchomik/pytest-spec/blob/1d4eefbe425bcdec1a117cfc0a16dfa680b27f62/test/test_formats/test_describe_format.py#L57


### pytest-testdox

https://pypi.org/project/pytest-testdox/

Add test reporter
```
pipenv install pytest-testdox
```

Create a test using annotations:
- `@pytest.mark.describ`
- `@pytest.mark.it`

Eg.
```python
import pytest

def increment(x):
    return x + 1

@pytest.mark.describe('#increment')
class TestIncrement:

        @pytest.mark.it('If given 0, should return 1')
        def test(self):
            assert increment(0) == 1
```

Run
```
pytest --testdox
```

