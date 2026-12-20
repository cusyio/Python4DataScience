.. SPDX-FileCopyrightText: 2020 cusy GmbH
..
.. SPDX-License-Identifier: BSD-3-Clause

prek checks
===========

`pre-commit-hooks <https://github.com/pre-commit/pre-commit-hooks>`_
    The pre-commit framework already includes a whole range of checks,
    including:

    ``check-added-large-files``
        prevents large files from being transferred
    ``check-case-conflict``
        searches for files that would conflict in case-insensitive file systems
    ``check-executables-have-shebangs``
        ensures that (non-binary) executable files have a shebang line
    ``check-shebang-scripts-are-executable``
        ensures that (non-binary) files with a shebang line are executable
    ``check-merge-conflict``
        searches for files that contain merge conflict strings
    ``check-symlinks``
        checks for symlinks that point to nothing
    ``destroyed-symlinks``
        detects symlinks that have been changed to regular files containing the
        path to which the symlink points
    ``no-commit-to-branch``
        protects branches from being committed

`pygrep-hooks <https://github.com/pre-commit/pygrep-hooks>`_
    provides regular expressions for Python and reStructuredText, including:

    ``python-no-log-warn``
        checks for the deprecated :meth:`.warn` method in Python loggers
    ``python-use-type-annotations``
        enforces the use of type annotations instead of type comments
    ``rst-backticks``
        detects the use of single backticks when writing reStructuredText
    ``rst-directive-colons``
        detects that reStructuredText directives do not end with a colon or a
        space before the colon
    ``rst-inline-touching-normal``
        detects that inline code is used within normal text
    ``text-unicode-replacement-char``
        prevents files that contain UTF-8 Unicode replacement characters

.. seealso::
    * `Supported hooks <https://pre-commit.com/hooks.html>`_
    * `Sourcegraph: file:^\.pre-commit-config\.yaml$
      <https://sourcegraph.com/search?q=context:global+file:%5E.pre-commit-hooks.yaml>`_
    * `Sourcegraph: file:^\.pre-commit-hooks\.yaml$ \"types: [python]\"
      <https://sourcegraph.com/search?q=context:global+file:%5E.pre-commit-hooks.yaml%24+%22types:+%5Bpython%5D%22>`_

Python
------

`Python Code Quality Authority <https://github.com/pycqa>`_
    Code quality tools (and plugins) for the Python programming language:

    `PyCQA/isort <https://github.com/PyCQA/isort>`_
        sorts Python imports
    `PyCQA/flake8 <https://github.com/PyCQA/flake8>`_
        helps enforce a consistent Python coding style
    `PyCQA/autoflake <https://github.com/PyCQA/autoflake>`_
        removes unused imports and unused variables from Python code
    `PyCQA/bandit <https://github.com/PyCQA/bandit>`_
        Tool for finding security vulnerabilities in Python code
    `pylint-dev/pylint <https://github.com/pylint-dev/pylint>`_
        Python linter
    `prospector-dev/prospector <https://github.com/prospector-dev/prospector>`_
        analyses Python code using Prospector
    `PyCQA/doc8 <https://github.com/PyCQA/doc8>`_
        runs doc8 to lint documentation
    `PyCQA/docformatter <https://github.com/PyCQA/docformatter>`_
        formats docstrings in accordance with :pep:`257`
    `PyCQA/pydocstyle <https://github.com/PyCQA/pydocstyle>`_
        static analysis tool for checking compliance with Python docstring
        conventions

`astral-sh/ruff-pre-commit <https://github.com/astral-sh/ruff-pre-commit>`_
    pre-commit hook for :doc:`../../../qa/ruff`

:doc:`../../../qa/black`
    for formatting Python code

    ``black``
        Python code formatter
    ``black-jupyter``
        Python code formatter for Jupyter notebooks

`asottile/reorder-python-imports <https://github.com/asottile/reorder-python-imports>`_
    reorders imports in Python files
`pre-commit/mirrors-autopep8 <https://github.com/pre-commit/mirrors-autopep8>`_
    provides `autopep8 <https://github.com/hhatto/autopep8>`__ for prek
`pre-commit/mirrors-mypy <https://github.com/pre-commit/mirrors-mypy>`_
    provides `mypy <https://github.com/python/mypy>`__
`scientific-python/cookie <https://github.com/scientific-python/cookie>`_
    evaluates existing repositories against the `Scientific Python guidelines
    <https://learn.scientific-python.org/development/>`_
`pypa/pip-tools <https://github.com/pypa/pip-tools>`_
    automatically compiles dependencies
`asottile/pyupgrade <https://github.com/asottile/pyupgrade>`_
    automatically updates the syntax for newer versions
`asottile/dead <https://github.com/asottile/dead>`_
    detects dead Python code
`Lucas-C/pre-commit-hooks-safety <https://github.com/Lucas-C/pre-commit-hooks-safety>`_
    analyses Python requirements for known security vulnerabilities

.. _nbqa:

Jupyter Notebooks
-----------------

`nbQA <https://github.com/nbQA-dev/nbQA>`__
    runs :doc:`../../../qa/isort`, pyupgrade, :doc:`../../../qa/mypy`, pylint,
    :doc:`../../../qa/flake8` and more on Jupyter Notebooks:

    ``nbqa``
        runs every standard Python code quality tool on a Jupyter Notebook
    ``nbqa-black``
        runs :doc:`../../../qa/black` on a Jupyter notebook
    ``nbqa-check-ast``
        runs ``check-ast`` on a Jupyter notebook
    ``nbqa-flake8``
        runs :doc:`../../../qa/flake8` on a Jupyter notebook
    ``nbqa-isort``
        runs :doc:`../../../qa/isort` on a Jupyter notebook
    ``nbqa-mypy``
        runs :doc:`../../../qa/mypy` on a Jupyter notebook
    ``nbqa-pylint``
        runs ``pylint`` on a Jupyter notebook
    ``nbqa-pyupgrade``
        runs ``ppyupgrade`` on a Jupyter notebook
    ``nbqa-yapf``
        runs ``yapf`` on a Jupyter notebook
    ``nbqa-autopep8``
        runs ``autopep8`` on a Jupyter notebook
    ``nbqa-pydocstyle``
        runs ``pydocstyle`` on a Jupyter notebook
    ``nbqa-ruff``
        runs :doc:`../../../qa/ruff` on a Jupyter notebook

`nbstripout <https://github.com/kynan/nbstripout>`_
    removes the output from Jupyter notebooks

Shell scripts
-------------

`shellcheck-py/shellcheck-py <https://github.com/shellcheck-py/shellcheck-py>`_
    Python wrapper that provides a `shellcheck <https://shellcheck.net/>`_
    binary
`openstack/bashate <https://opendev.org/openstack/bashate>`_
    Tool for enforcing coding guidelines for Bash programmes

C, C++
------

`pre-commit/mirrors-clang-format <https://github.com/pre-commit/mirrors-clang-format>`_
    is an automatic code formatter from the
    `LLVM-/Clang <https://clang.llvm.org/docs/ClangFormat.html>`_ project

Web
---

`pre-commit/mirrors-csslint <https://github.com/pre-commit/mirrors-csslint>`_
    provides `csslint <https://github.com/CSSLint/csslint>`__
`pre-commit/mirrors-scss-lint <https://github.com/pre-commit/mirrors-scss-lint>`_
    provides `scss-lint <https://github.com/sds/scss-lint>`__
`pre-commit/mirrors-eslint <https://github.com/pre-commit/mirrors-eslint>`_
    provides `eslint <https://github.com/eslint/eslint>`__
`pre-commit/mirrors-fixmyjs <https://github.com/pre-commit/mirrors-fixmyjs>`_
    provides `fixmyjs <https://github.com/jshint/fixmyjs>`__
`pre-commit/mirrors-prettier <https://github.com/pre-commit/mirrors-prettier>`_
    provides `prettier <https://github.com/prettier/prettier>`__
`standard/standard <https://github.com/standard/standard>`_
    JavaScript style guide, linter and formatter

Configuration files
-------------------

`pyproject-fmt <https://github.com/tox-dev/pyproject-fmt>`_
    formats :file:`pyproject.toml` files
`validate-pyproject <https://github.com/abravalheri/validate-pyproject>`_
    validates :file:`pyproject.toml` files
`python-jsonschema/check-jsonschema <https://github.com/python-jsonschema/check-jsonschema>`_
    for JSON Schema validation using pre-commit hooks and :ref:`github-actions`
    workflows
`rhysd/actionlint <https://github.com/rhysd/actionlint>`_
    is a static analyser for :ref:`github-actions` workflow files
`google/yamlfmt <https://github.com/google/yamlfmt>`_
    is an extensible command-line tool and library for formatting
    :doc:`/data-processing/serialisation-formats/yaml/index` files
`adrienverge/yamllint <https://github.com/adrienverge/yamllint>`_
    checks not only for syntactic correctness, but also for irregularities such
    as duplicate keys and formatting issues such as line length, leading spaces,
    indentation, :abbr:`etc (et cetera)`.

Text, documentation and prose
-----------------------------

`adamchainz/blacken-docs <https://github.com/adamchainz/blacken-docs>`_
    applies :doc:`../../../qa/black` to Python code blocks in documentation
    files
`crate-ci/typos <https://github.com/crate-ci/typos>`_
    finds and corrects spelling mistakes in source code
`amperser/proselint <https://codeberg.org/amperser/proselint>`_
     a linter for English prose
`codespell-project/codespell <https://github.com/codespell-project/codespell>`_
    checks code for common spelling mistakes

Commit messages
---------------

`jorisroovers/gitlint <https://github.com/jorisroovers/gitlint>`_
    checks your commit messages for compliance with stylistic guidelines
`commitizen-tools/commitizen <https://github.com/commitizen-tools/commitizen>`_
    creates commit rules for projects – automatic version increment and
    changelog generation

.. _preck-sec:

Secret Scanning and Security
----------------------------

`sirwart/ripsecrets <https://github.com/sirwart/ripsecrets>`_
    prevents secret keys from being included in your source code
`Yelp/detect-secrets <https://github.com/Yelp/detect-secrets>`_
    detects high-entropy strings that are likely to be passwords
    um Passwörter handelt
`trufflesecurity/trufflehog <https://github.com/trufflesecurity/trufflehog>`_
    finds, checks and analyses leaked login credentials
`gitleaks/gitleaks <https://github.com/gitleaks/gitleaks>`_
    detects sensitive data such as passwords, API keys and tokens in Git
    repositories, files and anything available via ``stdin``
`thoughtworks/talisman <https://github.com/thoughtworks/talisman>`_
    for detecting and preventing confidential information from being checked in

Licences
--------

`fsfe/reuse-tool <https://codeberg.org/fsfe/reuse-tool>`_
    is a tool for complying with the `REUSE <https://reuse.software>`_
    recommendations
`kontrolilo <https://github.com/kontrolilo/kontrolilo>`_
    a tool for checking the licences of OSS dependencies
