
# Experiment: Automated Application Deployment Using CI/CD Pipeline

## Aim
To design and implement an automated application deployment solution using AWS CI/CD services.

## Requirements
- AWS Account
- Amazon S3
- AWS CodeCommit
- AWS CodePipeline
- HTML file (index.html)

## Procedure

### Step 1: Create an S3 Bucket
1. Open AWS Management Console and search for S3.
2. Click Create bucket.
3. Enter bucket name: `cicd-068`.
4. Select region: Europe (Stockholm) - `eu-north-1`.
5. Click Create bucket.

### Step 2: Enable Static Website Hosting
1. Open the S3 bucket.
2. Go to Properties.
3. Find Static website hosting and click Edit.
4. Enable static website hosting.
5. Select Host a static website.
6. Enter `index.html` as the index document.
7. Save changes.

### Step 3: Configure Bucket Permissions
1. Open the Permissions tab.
2. Edit Block public access settings and disable the blocking.
3. Add the following bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cicd-068/*"
    }
  ]
}
```

4. Save the policy.

### Step 4: Create a CodeCommit Repository
1. Open AWS CodeCommit.
2. Click Create repository.
3. Enter repository name: `dept-site`.
4. Create the repository.
5. Upload the `index.html` file to the `main` branch.

**Initial HTML Code (Version 1):**

```html
<!DOCTYPE html>
<html>
<head>
    <title>CI/CD Deployment</title>
</head>
<body>
    <h1>Version 1</h1>
    <p>My first automated deployment.</p>
</body>
</html>
```

### Step 5: Create a CodePipeline
1. Open AWS CodePipeline.
2. Click Create pipeline.
3. Enter pipeline name: `dept-site-pipeline`.
4. Select New service role.
5. Click Next.

### Step 6: Configure Source Stage
1. Select AWS CodeCommit as the source provider.
2. Select repository `dept-site`.
3. Choose branch `main`.
4. Click Next.

### Step 7: Configure Build and Deploy Stages
1. Skip the Build stage.
2. Select Amazon S3 as the Deploy provider.
3. Select bucket `cicd-068`.
4. Enable Extract file before deploy.
5. Create the pipeline.

### Step 8: Test Automatic Deployment
1. Open the CodeCommit repository.
2. Edit `index.html`.
3. Change Version 1 to Version 2.

**Updated HTML Code (Version 2):**

```html
<!DOCTYPE html>
<html>
<head>
    <title>CI/CD Deployment</title>
</head>
<body>
    <h1>Version 2</h1>
    <p>My application was automatically deployed.</p>
</body>
</html>
```

4. Commit the changes to the `main` branch.
5. CodePipeline automatically detects the changes and starts execution.
6. Wait until the pipeline execution succeeds.
7. Open the S3 static website endpoint.
8. Verify that Version 2 is displayed.

## Architecture

AWS CodeCommit → AWS CodePipeline → Amazon S3 → Static Website

## Result

Successfully designed and implemented an automated application deployment solution using AWS CodeCommit, AWS CodePipeline and Amazon S3. Changes committed to the source repository were automatically detected and deployed to the S3 static website. Version 2 was successfully verified.

