.. SPDX-FileCopyrightText: 2026 cusy GmbH
..
.. SPDX-License-Identifier: BSD-3-Clause

CodSpeed
========

`CodSpeed <https://codspeed.io>`_ for performance regression testing displays
differentiated `flame graphs <https://www.brendangregg.com/flamegraphs.html>`_,
allowing you to pinpoint exactly what has become slower, commit by commit.
CodSpeed runs alongside :doc:`python-basics:test/libs/pytest/index` and
:doc:`python-basics:test/libs/tox` on any computer, as well as in GitHub Actions,
:doc:`GitLab CI </productive/git/advanced/gitlab/ci-cd/index>` and other services.

Installation
------------

`pytest-codspeed <https://github.com/CodSpeedHQ/pytest-codspeed>`_ is a
:doc:`python-basics:test/libs/pytest/index` plugin that can be easily installed
using :term:`uv`:

.. code-block:: console

   $ uv add --group benchmark pytest-codspeed

Usage
-----

You can then use CodSpeed in your tests with the ``@pytest.mark.benchmark``
:doc:`decorator <python-basics:functions/decorators>`, for example:

.. code-block:: python
   :caption: test_bench_squares.py

   import pytest


   @pytest.mark.benchmark
   @pytest.mark.parametrize("size", [int(1e5), int(1e6), int(1e7), int(1e8)])
   def test_parametrized_benchmark(benchmark, size):
       data = list(range(6))
       sqrs = sum(i**2 for i in data)

However, as this measures the entire function, it is advisable to use the
benchmark :doc:`fixture <python-basics:test/libs/pytest/fixtures>` ``benchmark``
to precisely control which code is measured:

.. code-block:: python
   :caption: test_bench_squares.py

   @pytest.mark.parametrize("size", [int(1e5), int(1e6), int(1e7), int(1e8)])
   def test_mean_performance(benchmark):
       data = list(range(6))
       sqrs = benchmark(lambda: sum(i**2 for i in data))

.. seealso::
   * `pytest-codspeed documentation
     <https://codspeed.io/docs/reference/pytest-codspeed>`_

Running benchmarks locally
--------------------------

If you want to run the benchmark tests locally, you can use the pytest flag
``--codspeed``:

.. code-block:: pytest

   $ uv run pytest tests/ --codspeed
   ============================= test session starts =============================
   platform darwin -- Python 3.14.6, pytest-9.1.1, pluggy-1.6.0
   codspeed: 5.0.3 (enabled, mode: walltime, callgraph: not supported, timer_resolution: 41.7ns)
   rootdir: /Users/veit/sandbox/codspeed-example
   configfile: pyproject.toml
   plugins: xdist-3.8.0, codspeed-5.0.3
   collected 4 items

   tests/test_bench_squares.py ....                                        [100%]

                                  Benchmark Results
   ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━┳━━━━━━━┓
   ┃                                        ┃    Time ┃   Rel. ┃     Run ┃       ┃
   ┃                              Benchmark ┃  (best) ┃ StdDev ┃    time ┃ Iters ┃
   ┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━╇━━━━━━━┩
   │    test_parametrized_benchmark[100000] │ 221.26… │   1.6% │   2.99s │   938 │
   │   test_parametrized_benchmark[1000000] │  16.6ms │   2.4% │   3.00s │    88 │
   │  test_parametrized_benchmark[10000000] │ 407.8ms │   0.4% │   2.87s │     7 │
   │ test_parametrized_benchmark[100000000] │   4.39s │   0.0% │   4.39s │     1 │
   └────────────────────────────────────────┴─────────┴────────┴─────────┴───────┘

   ================================ 4 benchmarked ================================

   ============================= 4 passed in 27.99s ==============================

Command-line options
--------------------

:samp:`--codspeed`
    enables the :doc:`pytest plugin <python-basics:test/libs/pytest/plugins>`
    ``pytest-codspeed`` for the test session.
:samp:`--codspeed-mode [auto|simulation|walltime|memory]`
    The default value is ``auto``.

    ``auto``
        automatically selects the measurement instrument based on the environment
    ``simulation``
        selects the `CPU simulation instrument
        <https://codspeed.io/docs/instruments/cpu>`_

    .. _walltime:

    ``walltime``
        selects the `walltime instrument
        <https://codspeed.io/docs/instruments/walltime>`_, which automatically
        generates `flame graphs <https://www.brendangregg.com/flamegraphs.html>`_
        for each benchmark from the profiling data.

        :samp:`--codspeed-warmup-time {[NUMBER]}`
            The default value is ``0``.

            The warm-up time in seconds.

        :samp:`--codspeed-max-time {[NUMBER]}`
            The default value is ``1``.

            The maximum execution time in seconds.

        :samp:`--codspeed-max-rounds {[NUMBER]}`
            The default value is ``100``.

            The maximum number of runs.

    ``memory``
        selects the `Memory instrument
        <https://codspeed.io/docs/instruments/memory>`_

Running benchmarks with tox
---------------------------

You can also use Codspeed with :doc:`python-basics:test/libs/tox`. To do this, you
can configure tox, for example, in the :ref:`project.toml <pyproject-toml>` file
as follows:

.. code-block:: toml
   :caption: pyproject.toml

   [dependency-groups]
   benchmark = [
     { include-group = "tests" },
     "pytest-codspeed",
     "pytest-xdist[psutil]",
   ]

   [tool.tox]
   env_list = ["codspeed"]

   [tool.tox.env.codspeed]
   dependency_groups = "benchmark"
   commands = "pytest -n auto --codspeed bench"

Running the benchmarks in your :term:`CI`
-----------------------------------------

GitHub Action
~~~~~~~~~~~~~

In GitHub, you can use the ``CodSpeedHQ/action`` to run the benchmarks:

.. literalinclude:: codspeed.yml
   :caption: .github/workflows/codspeed.yml
   :language: yaml

GitLab CI
~~~~~~~~~

In GitLab, you can configure the following in the :file:`.gitlab-ci.yml` file:

.. code-block:: yaml
   :caption: .gitlab-ci.yml

   variables:
     UV_VERSION: 0.14
     PYTHON_VERSION: 3.15
     BASE_LAYER: trixie-slim

   workflow:
     rules:
       - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
       - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

   codspeed:
     stage: codspeed
     image: ghcr.io/astral-sh/uv:$UV_VERSION-python$PYTHON_VERSION-$BASE_LAYER
     variables:
       UV_CACHE_DIR: .uv-cache
     cache:
       - key:
           files:
             - uv.lock
         paths:
           - $UV_CACHE_DIR
     before_script:
       - uv sync --group benchmark
       - curl -fsSL https://codspeed.io/install.sh | sh -s -- --quiet
     script:
       - codspeed run --mode simulation -- pytest tests/ --codspeed
     after_script:
       - uv cache prune --ci
