# The code styles we implement for this project are

## Sphinx Docstrings and type hints

We will use the Sphinx style of docstrings, type hints to describe parameters and return variables' type

```py
def sphinx_docstrings(num1: int, num2: int) -> int:
    """Add up two integer numbers.

    This function simply wraps the ``+`` operator, and does not
    do anything interesting, except for illustrating what
    the docstring of a very simple function looks like.

    :param num1: First number to add.
    :param num2: Second number to add.
    :returns:  The sum of ``num1`` and ``num2``.
    :raises AnyError: If anything bad happens.
    """
    return num1 + num2
```

## Imports will be on separate lines and Absolute imports

```py
from kuhub.models import post
```

## Naming Convention

* Variables are named using Snake Case. i.e. `example_veriable` 
* Classes are named using Camel Case. i.e. `ExampleClass`
* Constant variables are named in all capitals letters with underscores. i.e. `CONSTANT_VARIABLE`

## Indentation

We will use 4 spaces per indentation level. (Or taps to stay consistent)

## Style Checker

We will run `flake8`, `pylint`, and `mypy` when pushing code to the remote repository.

