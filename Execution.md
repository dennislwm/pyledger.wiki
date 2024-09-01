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