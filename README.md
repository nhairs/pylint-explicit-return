# pylint-explicit-return

[![PyPi](https://img.shields.io/pypi/v/pylint-explicit-return.svg)](https://pypi.python.org/pypi/pylint-explicit-return/)
[![PyPI - Status](https://img.shields.io/pypi/status/pylint-explicit-return)](https://pypi.python.org/pypi/pylint-explicit-return/)
[![Python Versions](https://img.shields.io/pypi/pyversions/pylint-explicit-return.svg)](https://github.com/nhairs/pylint-explicit-return)
[![License](https://img.shields.io/github/license/nhairs/pylint-explicit-return.svg)](https://github.com/nhairs/pylint-explicit-return)
![Build Status](https://github.com/nhairs/pylint-explicit-return/actions/workflows/test.yml/badge.svg)

> Explicity is better than implicit.
> > The Zen of Python (PEP 20)

`pylint-explicit-return` is a Pylint plugin that prevents implicit returns in your Python code.

Adds `missing-explicit-return` (`C8716`) message.

## Setup

Add the plugin and disable `useless-return` in your project's `pyproject.toml`. If those lists already exist, append these entries.

```toml
[tool.pylint.main]
load-plugins = ["pylint_explicit_return"]

[tool.pylint.messages_control]
disable = ["useless-return"]
```

Pylint's `inconsistent-return-statements` rule can remain enabled.

## How code is checked

The checker analyzes every function body independently, including methods, tests, nested functions, coroutines, and generators. A final `yield` or `await` can resume and fall through. Use a bare `return` to end an async generator explicitly. Return annotations such as `NoReturn` have no effect on the diagnostic. For example, the bare return supplies an explicit exit when this async generator resumes after yielding its last item.

```python
async def numbers():
    yield 1
    return
```

The checker skips `.pyi` files, typing overload signatures, and abstract or protocol methods whose bodies contain only a docstring, `pass`, or an ellipsis. It checks executable implementations and ordinary placeholder functions.

The analysis is conservative about dynamic Python behavior. It treats unknown iterables as potentially empty, considers exceptions from expressions and possible handler matches, and assumes a context manager may suppress an exception. It can therefore report fallthrough when a handler is unreachable or a context manager never suppresses exceptions. Calls are assumed able to return, and `match` exhaustiveness depends on an unguarded irrefutable pattern or a subsequent exit.

For example, the checker can flag the following function. It considers a path where the manager suppresses an exception raised while evaluating the return expression. Python's `nullcontext()` propagates the exception.

```python
from contextlib import nullcontext


def item_count(items: list[str]) -> int:
    with nullcontext():
        return len(items)
```

## Bugs, Feature Requests etc
Please [submit an issue on github](https://github.com/nhairs/setuptools-git-metadata/issues).

In the case of bug reports, please help us help you by following best practices [^1^](https://marker.io/blog/write-bug-report/) [^2^](https://www.chiark.greenend.org.uk/~sgtatham/bugs.html).

In the case of feature requests, please provide background to the problem you are trying to solve so to help find a solution that makes the most sense for the library as well as your usecase.

## Contributing

Contributions are welcome.

### Generative AI Policy

The continued quality, stability, and stewardship of the package is a responsibility that the maintainers take seriously.

Low effort submissions actively work against the maintainers. Every issue and pull request is considered and reviewed by the maintainers, taking a non-trivial amount of time and effort.

The use of AI tools is allowed with the following conditions:

**Human Supervision and Responsibility**: AI tools must be under supervision of a real human who takes legal and technical responsibility for all contributions made.

This means no fully autonomous systems.

**Quality**: Ensure that your submission is actually valuable to the project and meets quality expectations. If you cannot explain and defend the changes you submit, do not submit them.

**Human Communication**: Interactions with the maintainers must be by humans. [Don't be a meat-proxy](https://gruhn.me/blog/2026-08-03/).

AI tools are cheap, if the maintainers want to talk to an AI tool they will use their own.

The only exceptions to this is when a human is interacting with their own AI tools on their own pull requests, or the AI tools of the maintainers. Abuse of this exception will lead to banning.

**AI Disclosure**: The use of AI tools **must** be declared.

For issues and pull requests you should append a disclosure similar to the following template:

```md
## AI Disclosure

This <issue,pull-request> was created using: <list of tools and models e.g. 'Hermes, OpenAI models, Calude models, and Deepseek models.'>.
```

**Violations**: Low quality submissions may be closed without discussion. Repeat offenders will be blocked from the project.

### Local Development

```sh
uv sync --group dev
uvx tox -e lint
uvx tox
```

## Licence
This project is licenced under the MIT Licence - see [`LICENCE`](https://github.com/nhairs/pylint-explicit-return/blob/main/LICENCE).

## Authors
A project by Nicholas Hairs - [www.nicholashairs.com](https://www.nicholashairs.com).
