# Run `ledger.py` on a CSV or an XLS file

This runbook should be performed by the DevSecOps Engineer.

<details>
    <summary>Click here to run ledger.py on a CSV or an XLS file.</strong></summary>

1. Open a shell and run the command `python ledger.py <INPUT_FILE> <RULES_FILE>`. For example:

```sh
cd app
pipenv shell
python ledger.py ../input/input_hsbc.csv ../rules/rules_hsbc.yaml
```

2. If successful, you should see a new file `app/output.txt` that contains your ledger file.

</details>

# Create a `rules.yaml` file based on `schema.json`.

This runbook should be performed by the User.

<details>
    <summary>Click here to create a rules.yaml file based on schema.json.</strong></summary>

1. Open an editor and create a `rules.yaml` file with a basic structure.

    ```yaml
    input:
      csv:
        header:
          date:
          description:
          amount:
          deposit:
          withdraw:
    output:
      path: "path/to/output/file"
      amount:
        prefix: "USD"

    rules:
      income:
        - transaction_type: "income"
          description: "Salary"
          debit_account: "Bank"
          credit_account: "Income"
      expense:
        - transaction_type: "expense"
          description: "Rent"
          debit_account: "Expense"
          credit_account: "Bank"
    ```

2. **Fill in Data**: Populate the fields with appropriate data.
    * Replace placeholder values in the headers and transactions with actual references.

3. **Validate your YAML**: Run `check-jsonschema --schemafile schema.json rules.yaml`.

    Here’s an example for clarity:

    ```yaml
    input:
      csv:
        header:
          date: "Transaction Date"
          description: "Description"
          amount: "Amount"
    output:
      path: "output.txt"
      amount:
        prefix: "$"

    rules:
      income:
        - transaction_type: "*income*"
          description: "Monthly Salary"
          debit_account: "Personal Account"
          credit_account: "Salary Account"
      expense:
        - transaction_type: "*expense*"
          description: "Mortgage Payment"
          debit_account: "Mortgage Account"
          credit_account: "Personal Account"
    ```

</details>