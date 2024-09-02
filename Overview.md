# Workflow

This project uses several methods and products to optimize your workflow.

* [X] Use a version control system (**GitHub**) to track your changes and collaborate with others.
* [X] Use a cloud LLM (**ChatGPT**) to facilitate shaping and writing playbook and runbooks.
* [X] Use a diagram as code tool (**Mermaid**) to draw any system design or diagram.
* [X] Use a Python LLM-enabled CLI (**Aider.chat**) to facilitate coding.
* [X] Use a build tool (**Makefile**) to automate your build tasks.
* [X] Use a package manager (**pipenv**) to manage your dependencies.
* [X] Use a testing framework (**pytest**) to automate your testing.
* [X] Use a linter (**check-jsonschema**) to lint the rules YAML file.
* [X] Use a pre-commit hook (**pre-commit**) to lint and test changes on a `git commit`.
* [ ] Use a containerization platform (**Docker**) to run your application in any environment.

# Roadmap

This project has the following tasks planned for its roadmap:

## Feature

* [X] Add `output.amount.prefix` to allow customisable prefix for the output amount, e.g. `$`.
* [X] Add `output.filename` to allow customisable output filename, e.g. `output.txt`.

## Fix

* [X] Replace any special characters and UPPER case letters within `description` with spaces and small case letters.

# Trace Python Main Application

```mermaid
%%{ init: { 'theme': 'dark' } }%%
gantt
    title Trace Showing Python Main Application
    dateFormat x
    axisFormat %S.%L

    section ledger.py
    main                                : 0, 900ms
    Typer.parse_argument                : crit, code1, 0, 100ms
    Processor.__init__                  : code2, after code1, 400ms
    Processor.load_rules                : code3, after code1, 100ms
    Processor.get_headers               : code4, after code3, 100ms
    Processor.__get_first_row           : code5, after code4, 100ms
    Processor.load_input_files          : after code5, 100ms
    Processor.sort_transactions         : code6, after code2, 100ms
    Processor.normalize_transactions    : code7, after code6, 100ms
    Processor.transform_transactions    : code8, after code7, 100ms
    file.write                          : after code8, 100ms
```

# Understanding the JSON Schema

The `schema.json` outlines the following structure for the `rules.yaml` file:

* **input**: Contains specifications for input data formats (CSV/XLS).
  * `csv`: Specifies a header structure for CSV files.
  * `xls`: Specifies a header structure and sheet information for Excel files.

* **output**: Specifies the output settings.
  * `path`: The file path for saving the output. If empty, output to terminal.
  * `amount`: An object containing an optional `prefix` for the amount (default: `$`).

* **rules**: Contains two main arrays: `income` and `expense`.
  * Each array consists of transaction objects that outline transaction details.

## Key Definitions

* **header**:
  * Contains fields: `date`, `description`, `amount`, `deposit`, `withdraw`.

* **sheet**:
  * Specifies the starting row for Excel sheets (default: `1`).

* **transaction**:
  * Contains required fields: `transaction_type`, `debit_account`, `credit_account`.
    * `transaction_type`: a regex string used to match the input file description field.
  * Contains optional field: `description`.
    * if not specified, the input file description value is used as `description`.
