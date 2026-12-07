# slack_report_v0

Sprint 1 assignment — a daily paid-orders summary built from an orders CSV.

## How to run
1. CSV file to work with should be located in the `data` folder of the working directory where the script is located. (The example file is in the repository)
2. Create  .venv with `python3 -m venv .venv` command inside the project folder.
3. Activate .venv with `source .venv/bin/activate` command.
4. Run `python main.py` in terminal and check the output message. 

## What it does
The script opens csv file of the provided structure, processes it and validates the rows according to the requirements. 
After that, it aggregates the sum of the paid orders per each separate day from the parsed csv. 
The output is the structured text message with the time period in header, the body message with the aggregated sum of paid orders per each day.
The output also includes the count of rows with malformed values.

## Notes
- Time period in the header consists of the first and last days with paid orders from the csv
- Malformed rows are detected by validation process: dates of the certain format, correct statuses and valid amount (correct format and contains digits).
- If at least one value from the row is malformed the whole row is marked as an invalid one. 
- `amount` values from parsed csv string values are converted into the `Decimal` format instead of `float`, because `float` data format does not work as a usual human arithmetics and financial values require exactly such a way of work so we use `Decimal` data type. 
- Money values in the final output message is formatted as two digits after the '.' character. 
- If the csv is empty or all the rows are malformed, the script will output a message `"There are no paid orders for the period"` and the count of the malformed rows. 