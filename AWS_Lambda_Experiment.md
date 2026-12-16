
# Experiment 4: AWS Lambda Function Using Python

## Question
Develop a Python-based AWS Lambda function using AWS SDK to automate cloud operations.

## Aim
To create and test a Python-based AWS Lambda function that accepts two numbers and returns their sum.

## Requirements
- AWS Account
- AWS Lambda
- Python 3.12

## Python Code

```python
import json

def lambda_handler(event, context):
    a = int(event.get("a", 0))
    b = int(event.get("b", 0))

    return {
        'statusCode': 200,
        'body': json.dumps({
            "a": a,
            "b": b,
            "sum": a + b
        })
    }
```

## Test Event

```json
{
    "a": 23,
    "b": 10
}
```

## Output

```json
{
    "statusCode": 200,
    "body": "{\"a\": 23, \"b\": 10, \"sum\": 33}"
}
```

## Procedure
1. Open AWS Management Console.
2. Search for AWS Lambda.
3. Create a Lambda function using Python 3.12.
4. Open `lambda_function.py` and enter the above code.
5. Click Deploy.
6. Create a test event with the given JSON input.
7. Click Test and check the execution result.

## Result
Successfully created and tested an AWS Lambda function using Python to accept two numbers and return their sum.
