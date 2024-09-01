# Unit Testing
## Test cases for the `BaseProcessor.load_rules` method

1. **Valid Rules File**: Ensure that the method accepts a properly structured YAML rules file and successfully validates against the schema without raising any errors.
2. **Invalid Rules File**: Test with a malformed YAML file to check if it raises a parsing error.
3. **Validation Failure**: Provide a rules file that does not conform to the schema and assert that a `ValueError` is raised.
4. **Non-Existent File**: Attempt to load rules from a non-existent file to check that an appropriate error is raised, typically a `FileNotFoundError`.
5. **Empty Rules File**: Test how the method behaves when provided with an empty file, and assert that it raises a relevant error or warning.

## Test cases for the `BaseProcessor.sort_transactions` method

1. **Test with standard date formats**: Ensure that the method correctly sorts transactions when the input includes standard date formats.
2. **Test with mixed valid and invalid date formats**: Ensure that transactions with valid dates are sorted correctly, while invalid dates raise an exception.
3. **Test with identical timestamps**: Check if transactions with identical timestamps are handled correctly (e.g., maintaining their original order).
4. **Test with missing date values**: Attempt to sort transactions that has a missing date value to check that an appropriate error is raised, typically a `TypeError`.
5. **Test empty DataFrame**: Ensure that the method handles an empty DataFrame without errors.

## Test cases for the `BaseProcessor.transform_transactions` method

1. **Basic functionality**: Test the transformation of a basic transaction.
2. **No matching rules**: When there are no applicable rules for a given transaction.
3. **Negative amounts**: When transactions have negative amounts categorized as expenses.
4. **Empty data**: Providing an empty DataFrame to ensure it handles this gracefully.
5. **Different date formats**: Checking how it handles varying date formats.

## Test cases for the `CsvProcessor.load_input_file` method

1. **Test valid CSV file loading**: Verify that a valid CSV file is loaded into a DataFrame without errors.
2. **Test non-existent file**: Ensure that the method raises a `FileNotFoundError` when the provided file path does not exist.
3. **Test empty CSV file**: Check behavior when an empty CSV file is provided, verifying that it returns an empty DataFrame.

## Test cases for the `main` function

1. **Test that an error is raised for unsupported file formats**: Ensure that the appropriate error is generated when an unsupported file format is given.
