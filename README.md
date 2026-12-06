# slack_report_v0

Sprint 1 assignment — a daily paid-orders summary built from an orders CSV.

## How to run
<!-- TODO: write the run instructions (create/activate venv, then python main.py) -->
1. CSV file to work with should be located in the same folder where the script is. (The example file is in the repository)
2. Create or activate .venv & pip freeze the requirements
3. Run python main.py in terminal and check the output message. 

## What it does
<!-- TODO: 2–3 sentences — input, validation, aggregation, output -->
The script opens csv file of the provided structure, processes it and validates the rows according to the requirements. 
After that, it aggregates the sum of the paid orders per each separate day from the parsed csv. 
The output is the structured text message with the time period in header, the body message with the aggregated sum of paid orders per each day.
The outut also includes the count of rows with malformed values.

## Notes
<!-- TODO: anything worth noting (money precision, malformed handling) -->
- Time period in the header contains of the first and last days with paid orders from the csv
- Malformed rows are detected by validation process: dates of the ceratin format, correct statuses and valid amount (correct format and contains digits).
- If at least one value from the row is malformed the whole row is marked as an invalid one. 
- Money values in the final output message is formated as two digits after the '.' character. 