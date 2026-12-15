# Smart Sales Analyzer (AWS)

A serverless project that analyzes sales data automatically. Upload a CSV file to Amazon S3, and an AWS Lambda function calculates the results and saves them as a JSON summary.

## How it works

1. Upload `sales_data.csv` to an S3 bucket
2. The S3 upload triggers a Lambda function (Python)
3. Lambda reads the file and calculates total revenue, revenue by product, by region, and by month
4. The results are saved to `results/summary.json` in the same bucket

## Results

- Total revenue: 529,642.46
- Top product: Laptop
- Top region: East
- Best month: April 2026

## Screenshots

![S3 bucket](screenshots/s3-bucket.png)
![Summary result](screenshots/summary-result.png)
![Lambda function](screenshots/lambda-function.png)

## Tech Used

- AWS S3
- AWS Lambda
- Python (boto3, csv, json)

## Files

- `lambda_function.py`: the Lambda code
- `sales_data.csv`: sample data
