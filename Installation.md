# Configure `aider.chat` in your local repository

This runbook should be performed by the DevSecOps Engineer.

<details>
    <summary>Click here to configure aider.chat in your local repository.</strong></summary>

1. Open a bash terminal and navigate to your workspace > type the following command.

```sh
git clone https://github.com/dennislwm/pyledger
```

2. Create an file `.env` in your editor and copy and paste the content below, replacing the `<TOKEN>` with your API token.

```txt
export OPENAI_API_KEY=<TOKEN>
```

3. Create an `.aider.conf.yml` file, replace the `<MODEL>` with an LLM model, e.g. `openai/gpt-4o-mini`.

```yml
##########################################################
# Sample .aider.conf.yml
# This file lists *all* the valid configuration entries.
# Place in your home dir, or at the root of your git repo.
##########################################################

# Note: You can only put OpenAI and Anthropic API keys in the yaml
# config file. Keys for all APIs can be stored in a .env file
# https://aider.chat/docs/config/dotenv.html

#######
# Main:

## Specify the model to use for the main chat
model: <MODEL>
```

4. Navigate to your local repository `pyledger`, and type the command:

```sh
source .env
aider --version
```

</details>


> Note: You do not need to launch a virtual environment, if the package `aider-chat` was `pip` installed globally.

# Configure `gpt-pilot` in your local workstation

This runbook should be performed by the DevSecOps Engineer.

<details>
    <summary>Click here to configure gpt-pilot in your local workstation.</strong></summary>

1. Open a file explore > navigate to your installation folder for the Pythagora VS Code extension.

```sh
~/Documents/Pythagora/gpt-pilot
```

2. Open `config.json` and replace the `<API_TOKEN>` with your API token. Optionally, replace the `<AGENT_MODEL>` with a specific model, e.g. `gpt-4o-mini`.

```json
{
  "llm": {
    "openai": {
      "api_key": "<API_TOKEN>",
    }
  },
  "agent": {
    "default": {
      "provider": "openai",
      "model": "`<AGENT_MODEL>",
    },
    "CodeMonkey": {
      "provider": "openai",
      "model": "`<AGENT_MODEL>",
    },
    "CodeMonkey.describe_files": {
      "provider": "openai",
      "model": "`<AGENT_MODEL>",
    }
  }
}
```

3. Restart your VS Code application > Open a new or existing project > Create a new feature branch.

4. Click on Pythagora in the left-hand menu > Click Create New App.
  - Project Name: `pyledger-v0.3`

5. For existing projects, click **Import An Existing Project**.
  - Pythagora copies your existing project to a new folder under its workspace  `~/Documents/Pythagora/gpt-pilot/workspace/`.

6. Ensure you delete any sensitive files in the project under Pythagora workspace.
  - `.env`

7. For new projects, follow and complete the prompts.

</details>


# Create the project structure

This runbook should be performed by the Developer.

1. Create a new directory structure for your project with the following subdirectories and files.

```sh
pyledger/
|- .env
|- .gitignore
|- README.md
+- app/
   |- ledger.py
   |- Makefile
   +- tests/
      |- conftest.py
+- rules/
   |- rules_hsbc.yaml
```

# Create a `Makefile`

This runbook should be performed by the Developer.

<details>
    <summary>Click here to create a app/Makefile file.</strong></summary>

1. Create a new file `app/Makefile`.

```Makefile
.PHONY: default install_new install_test run shell shell_clean test test_verbose

default: test

install_new:
	pipenv install pandas==2.2.2 pyyaml==6.0.1 openpyxl==3.1.3 typer==0.12.3
	pipenv install --dev pytest==8.2.2

run:
	python ledger.py

shell:
	pipenv shell

shell_clean:
	pipenv --rm

test:
	PYTHONPATH=.:../ pytest

test_verbose:
	PYTHONPATH=.:../ pytest -v -s
```

</details>


# Use `check-jsonschema` to validate your rules

This runbook should be performed by the Developer.

The `app/schema.json` supports the following rules file in YAML format (Bold **`key`** means required):
- `input`: info for `<INPUT_FILE>`
  - `csv`: info for CSV file
    - `header`: header names
      - `date`: header name for date column (Default: `Date`)
      - `description`: header name for description column (Default: `Description`)
      - `amount`: header name for amount column (Default: `Amount`)
      - `withdraw`: header name for withdrawal column (Default: `Withdrawal`)
      - `deposit`: header name for deposit column (Default: `Deposit`)
  - `xls`: info for XLS file
    - `header`: header names (same as above)
    - `sheet`: info for XLS sheet
      - `first_row`: the first row in sheet to use as header (default: `1`)
- **`rules`**: rules applied to transform `<INPUT_FILE>` to `<OUTPUT_FILE>`
  - **`income`**: array of transformation rules for an income row to an output ledger record
    - `[-]`
      - **`transaction_type`**: regex string used to match one or more rows with the `<INPUT_FILE>` `description` column
      - `description`: description for ledger transaction (Default: value of the `<INPUT_FILE>` `description` column used)
      - **`debit_account`**: debit account for ledger transaction
      - **`credit_account`**: credit account for ledger transaction
  - **`expense`**: aarray of transformation rules for an expense row to an output ledger record (same as above)


<details>
    <summary>Click here to use check-jsonschema to validate your rules.</strong></summary>

1. Create a new file `app/schema.json`.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "input": {
      "type": "object"
    },
    "rules": {
      "type": "object"
    }
  }
}
```

2. Create a `rules.yaml` file:

```yml
input:
  csv:
    header:
      date: " Transaction Date"
      description: "Description"
      amount: "Amount"
rules:
  income:
    - transaction_type: "Maturity of Fixed Deposit"
      debit_account: "Assets:AU:Savings:HSBC"
      credit_account: "Assets:AU:Term:HSBC:Aug23"
    - transaction_type: "Interest"
      debit_account: "Assets:AU:Savings:HSBC"
      credit_account: "Income:AU:Interest"
  expense:
    - transaction_type: "*"
      debit_account: "Expenses:AU"
      credit_account: "Assets:AU:Savings:HSBC"
```

3. Open a shell terminal > run the following command to lint your `rules.yaml` file.

```sh
check-jsonschema --schemafile schema.json rules.yaml
```

4. You can lint all files in a folder as follows:

```sh
check-jsonschema --schemafile schema.json rules/*
```

5. If there are no validation errors, you should see the following output:

```sh
ok -- validation done
```

</details>
