### JSON to CSV
```python
# Simple script that takes in a json file and converts it to a csv file
def json_2_csv(json_file, csv_file):
    # Importing the necessary libraries
    import json
    import csv

    # Opening the json file and reading it
    with open(json_file) as file:
        data = json.load(file)

        # Opening the csv file and writing the data to it
        with open(csv_file, 'w') as file:
            csv_file = csv.writer(file)
            # Writing the header
            csv_file.writerow(data[0].keys())
            # Writing the data
            for row in data:
                csv_file.writerow(row.values())


if __name__ == "__main__":
    # get file name from user
    json_file = input("Enter the name of the csv file: ")

    # csv file name as same as json file name
    csv_file = json_file.split('.')[0] + '.csv'
    json_2_csv(json_file=json_file, csv_file=csv_file)

```