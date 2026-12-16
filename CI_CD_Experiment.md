# Experiment: Automated Application Deployment Using CI/CD Pipeline

## Aim
To design and implement an automated application deployment solution using AWS CI/CD services.

## Requirements
- AWS Account
- Amazon S3
- AWS CodeCommit
- AWS CodePipeline
- HTML file (`index.html`)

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
2. Edit Block public access settings and disable the blocking for this demonstration.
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

### Step 4: CodeCommit – Repository with index.html
1. Open AWS CodeCommit.
2. Click Create repository.
3. Enter repository name: `dept-site`.
4. Click Create repository.
5. Create a file named `index.html` and add the following code.

**index.html (Version 1):**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Department of Computer Science and Engineering</title>
</head>
<body>
    <h1>BNM Institute of Technology</h1>
    <h2>Department of Computer Science and Engineering</h2>
    <p>Version 1</p>
</body>
</html>
```

6. Commit the file to the `main` branch.

### Step 5: Create and Configure the Pipeline
1. Open AWS CodePipeline.
2. Click Create pipeline.
3. Select Build custom pipeline and click Next.
4. Enter pipeline name: `dept-site-pipeline`.
5. Select V2 as the pipeline type.
6. Select the service role option used during setup and proceed.
7. Under Source, select AWS CodeCommit.
8. Select repository `dept-site` and branch `main`.
9. Click Next.
10. Skip the Build stage and confirm Skip.
11. Skip the Test stage.
12. Under Deploy, select Amazon S3 as the provider.
13. Select bucket `cicd-068`.
14. Enable Extract file before deploy.
15. Click Next and Create pipeline.
16. Wait until Source and Deploy show Succeeded.

### Step 6: Verify Initial Deployment
1. Open Amazon S3.
2. Select bucket `cicd-068`.
3. Go to Properties.
4. Find Static website hosting and open the Bucket website endpoint.
5. Verify that the page displays Version 1.

### Step 7: Automatic Update
1. Open AWS CodeCommit and select repository `dept-site`.
2. Open `index.html` and click Edit.
3. Change Version 1 to Version 2.
4. Commit the changes to the `main` branch.
5. Open AWS CodePipeline.
6. A new pipeline execution starts automatically.
7. Wait until the pipeline execution succeeds.
8. Refresh the S3 website endpoint.
9. Verify that the page displays Version 2.

**Updated index.html (Version 2):**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Department of Computer Science and Engineering</title>
</head>
<body>
    <h1>BNM Institute of Technology</h1>
    <h2>Department of Computer Science and Engineering</h2>
    <h2>Department of Information Science and Engineering</h2>
    <p>Version 2</p>
</body>
</html>
```

## Architecture

AWS CodeCommit → AWS CodePipeline → Amazon S3 → Static Website

## Result

Successfully designed and implemented an automated application deployment solution using AWS CodeCommit, AWS CodePipeline and Amazon S3. The changes committed to the CodeCommit repository automatically triggered the pipeline, and the updated Version 2 website was successfully deployed and verified.
