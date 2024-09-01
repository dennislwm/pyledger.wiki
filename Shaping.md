# Create a `conftest.py` file

This runbook should be performed by the Developer with the [help](https://github.com/dennislwm/pyledger/blob/main/chat/openai.input.history.md#creating-unit-tests) of GPT-4o.

<details>
    <summary>Click here to create a app/tests/conftest.py file.</strong></summary>

1. Create a `app/tests/conftest.py` file.

```py
import pytest
import pandas as pd
import yaml
from typer.testing import CliRunner

@pytest.fixture
def sample_transactions():
    data = {
        "Date": ["2023/08/01", "2023/08/02"],
        "Description": ["Maturity of Fixed Deposit", "Interest"],
        "Amount": [70000, 1575]
    }
    return pd.DataFrame(data)

@pytest.fixture
def sample_rules():
    rules_yaml = """
    rules:
      - transaction_type: "Maturity of Fixed Deposit"
        debit_account: "Assets:AU:Savings:HSBC"
        credit_account: "Assets:AU:Term:HSBC:Aug23"
      - transaction_type: "Interest"
        debit_account: "Assets:AU:Savings:HSBC"
        credit_account: "Income:AU:Interest"
    """
    return yaml.safe_load(rules_yaml)

@pytest.fixture
def runner():
    return CliRunner()
```

</details>

# Create and run unit tests

This runbook should be performed by the Developer with the [help](https://github.com/dennislwm/pyledger/blob/main/chat/openai.input.history.md#create-unit-tests) of GPT-4o.

1. Create unit test files.

- **Testing function `load_input()`**

  <details>
      <summary>Click here to create a tests/test_load_input.py file.</strong></summary>

  ```py
  import pandas as pd
  import pytest

  from ledger import load_input_file

  def test_load_input_file_csv(tmp_path):
      csv_file = tmp_path / "input.csv"
      csv_file.write_text("Date,Description,Amount\n2023/08/01,Maturity of Fixed Deposit,70000\n2023/08/02,Interest,1575\n")
      df = load_input_file(csv_file)
      assert not df.empty
      assert df.shape == (2, 3)

  def test_load_input_file_xlsx(tmp_path):
      xlsx_file = tmp_path / "input.xlsx"
      df = pd.DataFrame({
          "Date": ["2023/08/01", "2023/08/02"],
          "Description": ["Maturity of Fixed Deposit", "Interest"],
          "Amount": [70000, 1575]
      })
      df.to_excel(xlsx_file, index=False)
      loaded_df = load_input_file(xlsx_file)
      assert not loaded_df.empty
      assert loaded_df.shape == (2, 3)
  ```

  </details>

- **Testing function `load_rules()`**

  <details>
      <summary>Click here to create a app/tests/test_load_rules.py file.</strong></summary>

  ```py
  def test_load_rules(tmp_path):
      yaml_file = tmp_path / "rules.yaml"
      rules_yaml = """
      rules:
        - transaction_type: "Maturity of Fixed Deposit"
          debit_account: "Assets:AU:Savings:HSBC"
          credit_account: "Assets:AU:Term:HSBC:Aug23"
        - transaction_type: "Interest"
          debit_account: "Assets:AU:Savings:HSBC"
          credit_account: "Income:AU:Interest"
      """
      yaml_file.write_text(rules_yaml)
      rules = load_rules(yaml_file)
      assert "rules" in rules
      assert len(rules["rules"]) == 2
  ```

  </details>

- **Testing function `transform_transactions()`**

  <details>
      <summary>Click here to create a app/tests/test_transform_transactions.py file.</strong></summary>

  ```py
  def test_transform_transactions(sample_transactions, sample_rules):
      output = transform_transactions(sample_transactions, sample_rules)
      assert len(output) == 2
      assert "2023/08/01 Maturity of Fixed Deposit" in output[0]
      assert "2023/08/02 Interest" in output[1]
  ```

  </details>

- **Testing function `main()`**

  <details>
      <summary>Click here to create a app/tests/test_main.py file.</strong></summary>

  ```py
  from ledger import app, main

  def test_main(tmp_path, runner):
      input_csv = tmp_path / "input.csv"
      rules_yaml = tmp_path / "rules.yaml"
      output_txt = tmp_path / "output.txt"

      input_csv.write_text("Date,Description,Amount\n2023/08/01,Maturity of Fixed Deposit,70000\n2023/08/02,Interest,1575\n")
      rules_yaml.write_text("""
      rules:
        - transaction_type: "Maturity of Fixed Deposit"
          debit_account: "Assets:AU:Savings:HSBC"
          credit_account: "Assets:AU:Term:HSBC:Aug23"
        - transaction_type: "Interest"
          debit_account: "Assets:AU:Savings:HSBC"
          credit_account: "Income:AU:Interest"
      """)

      result = runner.invoke(app, [str(input_csv), str(rules_yaml), str(output_txt)])
      assert result.exit_code == 0
      assert output_txt.read_text() == (
          "2023/08/01 Maturity of Fixed Deposit\n"
          "\tAssets:AU:Savings:HSBC                            70000\n"
          "\tAssets:AU:Term:HSBC:Aug23\n"
          "2023/08/02 Interest\n"
          "\tAssets:AU:Savings:HSBC                            1575\n"
          "\tIncome:AU:Interest"
      )
  ```

  </details>

2. Run the unit tests by typing `make test`.

```sh
PYTHONPATH=.:../ pytest -v -s
================================================= test session starts ==================================================
platform darwin -- Python 3.11.6, pytest-8.2.2, pluggy-1.5.0 -- /Users/dennislwm/.local/share/virtualenvs/app-M3_O-iuZ/bin/python
cachedir: .pytest_cache
rootdir: /Users/dennislwm/fx-git-pull/13pyledger/app
collected 5 items

tests/test_load_input.py::test_load_input_file_csv PASSED
tests/test_load_input.py::test_load_input_file_xlsx PASSED
tests/test_load_rules.py::test_load_rules PASSED
tests/test_main.py::test_main PASSED
tests/test_transform_transactions.py::test_transform_transactions PASSED

================================================== 5 passed in 0.05s ===================================================
```

# Create a main `ledger.py` file

This runbook should be performed by the Developer with the [help](https://github.com/dennislwm/pyledger/blob/main/chat/openai.input.history.md) of GPT-4o.

1. Create a `app/ledger.py` file.

  <details>
      <summary>Click here to create a app/ledger.py file.</strong></summary>

  ```sh
  import pandas as pd
  import yaml
  import typer
  from pathlib import Path

  app = typer.Typer()

  def load_input_file(file_path: Path):
      if file_path.suffix == '.csv':
          return pd.read_csv(file_path)
      elif file_path.suffix == '.xlsx':
          return pd.read_excel(file_path)
      else:
          raise ValueError("Unsupported file format. Please provide a CSV or XLSX file.")

  def load_rules(file_path: Path):
      with open(file_path, 'r') as file:
          return yaml.safe_load(file)

  def transform_transactions(transactions_df, rules):
      output = []
      for _, row in transactions_df.iterrows():
          date = row['Date']
          description = row['Description']
          amount = row['Amount']
          for rule in rules['rules']:
              if rule['transaction_type'] in description:
                  debit_account = rule['debit_account']
                  credit_account = rule['credit_account']
                  output.append(f"{date} {description}\n\t{debit_account:<50}{amount}\n\t{credit_account}")
                  break
      return output

  @app.command()
  def main(input_file: Path = typer.Argument(..., help="Path to the input CSV or XLSX file"),
          rules_file: Path = typer.Argument(..., help="Path to the rules YAML file"),
          output_file: Path = typer.Argument("output.txt", help="Path to the output TXT file")):
      transactions_df = load_input_file(input_file)
      rules = load_rules(rules_file)
      output = transform_transactions(transactions_df, rules)

      with open(output_file, 'w') as file:
          file.write("\n".join(output))

      typer.echo(f"Output has been saved to {output_file}")

  if __name__ == "__main__":
      app()
  ```

  </details>

# Create a `schema.json` file

This runbook should be performed by the Developer with the [help](https://github.com/dennislwm/pyledger/blob/main/chat/openai.input.history.md) of GPT-4o.

1. Create a `app/schema.json` file.

```json
{
  "$schema": "https://json-schema.org/draft-2020-12/schema",
  "title": "Transaction Schema",
  "type": "object",
  "properties": {
    "input": {
      "type": "object",
      "properties": {
        "csv": {
          "type": "object",
          "properties": {
            "header": {
              "type": "object",
              "properties": {
                "date": {
                  "type": "string",
                  "description": "Transaction Date"
                },
                "description": {
                  "type": "string",
                  "description": "Description"
                },
                "amount": {
                  "type": "string",
                  "description": "Amount"
                }
              },
              "required": ["date", "description", "amount"]
            }
          },
          "required": ["header"]
        },
        "xls": {
          "type": "object",
          "properties": {
            "header": {
              "type": "object",
              "properties": {
                "date": {
                  "type": "string",
                  "description": "Transaction Date"
                }
              },
              "required": ["date"]
            }
          },
          "required": ["header"]
        }
      },
      "required": ["csv", "xls"]
    },
    "rules": {
      "type": "object",
      "properties": {
        "income": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "transaction_type": {
                "type": "string",
                "description": "Type of transaction"
              },
              "description": {
                "type": "string"
              },
              "debit_account": {
                "type": "string",
                "description": "Account to debit"
              },
              "credit_account": {
                "type": "string",
                "description": "Account to credit"
              }
            },
            "required": ["transaction_type", "debit_account", "credit_account"]
          }
        },
        "expense": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "transaction_type": {
                "type": "string",
                "description": "Type of transaction"
              },
              "description": {
                "type": "string"
              },
              "debit_account": {
                "type": "string",
                "description": "Account to debit"
              },
              "credit_account": {
                "type": "string",
                "description": "Account to credit"
              }
            },
            "required": ["transaction_type", "debit_account", "credit_account"]
          }
        }
      },
      "required": ["income", "expense"]
    }
  },
  "required": ["input", "rules"]
}
```