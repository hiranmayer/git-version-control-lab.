# Experiment 4: AWS Lambda Function Using AWS SDK

## Aim
To develop a Python-based AWS Lambda function using the AWS SDK (Boto3) to automate cloud operations. The function lists the S3 buckets available in the AWS account and displays their names in the execution logs.

## Description
AWS Lambda is a serverless compute service that runs code without managing servers. Boto3 is the AWS SDK for Python, which allows a Lambda function to communicate with AWS services such as Amazon S3.

## Procedure

### Step 1: Create the Lambda Function
1. Open the [AWS Lambda Console](https://console.aws.amazon.com/lambda/).
2. Click **Create function** and select **Author from scratch**.
3. Enter function name: `lambda-demo`.
4. Select Python 3.15, if available. Otherwise, select the Python runtime specified by your lab environment.
5. Click **Create function**.

### Step 2: Configure the Execution Role
1. Open the Lambda function and go to **Configuration → Permissions**.
2. Under Execution role, click the role name.
3. On the IAM role page, click **Add permissions → Attach policies**.
4. Search for `AmazonS3ReadOnlyAccess`.
5. Select the policy and click **Add permissions**.

### Step 3: Add the Python Code
1. Return to the Lambda function page and open the **Code** tab.
2. Open `lambda_function.py`.
3. Replace the existing code with:

```python
import boto3

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    response = s3.list_buckets()

    print("List of S3 buckets")

    for bucket in response['Buckets']:
        print(bucket['Name'])

    return {
        'statusCode': 200,
        'body': 'S3 buckets listed successfully'
    }
```

4. Click **Deploy** to save the code.

### Step 4: Test the Function
1. Click **Test** and select **Create new test event**.
2. Enter event name: `Test event`.
3. Keep the default JSON event: `{}`.
4. Click **Save**, then click **Test**.
5. Check the execution result for a successful response.

### Step 5: View CloudWatch Logs
1. Open the [Amazon CloudWatch Console](https://console.aws.amazon.com/cloudwatch/).
2. Go to **Logs → Log groups**.
3. Open the log group `/aws/lambda/lambda-demo`.
4. Open the latest log stream.
5. View the printed S3 bucket names in the execution logs.

## Code Explanation

| Code element | Purpose |
|---|---|
| `import boto3` | Imports the AWS SDK for Python. |
| `boto3.client('s3')` | Creates an S3 service client. |
| `list_buckets()` | Retrieves the S3 buckets in the AWS account. |
| `response['Buckets']` | Accesses the list of bucket details. |
| `bucket['Name']` | Retrieves each bucket's name. |
| `print()` | Writes the bucket names to CloudWatch Logs. |
| `return` | Returns a successful response from the Lambda function. |

## Expected Log Output

```text
List of S3 buckets
cicd-068
cc-serverless-demo-2026-xyz
...
```

The actual bucket names depend on the buckets available in the AWS account.

## Result
The Python-based AWS Lambda function was created and executed successfully. It used Boto3 to list the S3 buckets in the AWS account, and the bucket names were displayed in Amazon CloudWatch Logs.
