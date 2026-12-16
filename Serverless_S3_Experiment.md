# Experiment 2: Design and Develop a Serverless Application Using Amazon S3

## Aim
To design and develop a serverless application using Amazon S3, AWS Lambda and AWS Step Functions.

## Requirements
- AWS Account
- Amazon S3
- AWS Lambda
- AWS Step Functions
- Python 3
- Boto3 AWS SDK

## Procedure

### Step 1: Create an S3 Bucket
1. Open the AWS Management Console.
2. Search for Amazon S3.
3. Click Create bucket.
4. Enter bucket name: `cc-serverless-demo-2026-xyz`.
5. Select the required AWS region.
6. Create the bucket.

### Step 2: Create the S3 Lambda Function
1. Open AWS Lambda.
2. Click Create function.
3. Select Author from scratch.
4. Enter the function name and select Python as the runtime.
5. Open the code editor and replace the existing code with the following.

**File: `lambda_function.py`**

```python
import json
import boto3

s3 = boto3.client('s3')

def lambda_handler(event, context):

    for record in event['Records']:

        bucket = record['s3']['bucket']['name']
        key = record['s3']['object']['key']

        response = s3.head_object(
            Bucket=bucket,
            Key=key
        )

        file_size = response['ContentLength']

        print("S3 bucket:", bucket)
        print("Uploaded file:", key)
        print("File size:", file_size, "bytes")

    return {
        'statusCode': 200,
        'body': json.dumps('File processed successfully!')
    }
```

6. Click Deploy to save the function.

### Step 3: Configure S3 Event Trigger
1. Open the Lambda function.
2. Select Add trigger.
3. Choose Amazon S3 as the source.
4. Select the created S3 bucket.
5. Configure the event type as Object Created.
6. Add the trigger.

### Step 4: Create the First Lambda Function
1. Create another Lambda function named `fn-step-one`.
2. Select Python as the runtime.
3. Add the following code and click Deploy.

**File: `fn-step-one`**

```python
import json

def lambda_handler(event, context):

    print("Step One executed successfully!")

    return {
        "statusCode": 200,
        "message": "Step One completed",
        "input": event
    }
```

### Step 5: Create the Second Lambda Function
1. Create another Lambda function named `fn-step-two`.
2. Select Python as the runtime.
3. Add the following code and click Deploy.

**File: `fn-step-two`**

```python
import json

def lambda_handler(event, context):

    name = event.get("name", "Student")

    print("Step Two executed")
    print("Hello", name)

    return {
        "statusCode": 200,
        "message": "Step Two completed successfully",
        "name": name
    }
```

### Step 6: Create a Step Functions State Machine
1. Open AWS Step Functions.
2. Click Create state machine.
3. Select the Standard workflow.
4. Choose to define the workflow using code.
5. Enter the following state machine definition.

**State Machine Definition:**

```json
{
  "StartAt": "StepOne",
  "States": {
    "StepOne": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:eu-north-1:404881857777:function:fn-step-one",
      "Next": "StepTwo"
    },
    "StepTwo": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:eu-north-1:404881857777:function:fn-step-two",
      "End": true
    }
  }
}
```

6. Create the state machine and configure the required Lambda invocation permissions.

### Step 7: Execute the State Machine
1. Open the created state machine.
2. Click Start execution.
3. Enter the following JSON input.

**Execution Input:**

```json
{
  "name": "Hiranmaye",
  "bucket": "cc-serverless-demo-2026-xyz"
}
```

4. Click Start execution.
5. Verify that StepOne executes successfully.
6. Verify that StepTwo executes successfully.
7. Check the execution details and output.

## Architecture

Amazon S3 → AWS Lambda → File Metadata Processing

AWS Step Functions → Step One Lambda → Step Two Lambda

## Result

Successfully designed and developed a serverless application using Amazon S3, AWS Lambda and AWS Step Functions. The Lambda function processes uploaded file information from S3, while Step Functions orchestrates the execution of two Lambda functions in sequence.
