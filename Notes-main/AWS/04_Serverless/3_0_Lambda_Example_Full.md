# S3 to Lambda with .NET and Terraform

A file uploaded to S3 triggers a .NET Lambda, which publishes a `FileUploaded` event to SNS.

**Flow:** Upload → S3 `ObjectCreated` → Lambda → SNS → subscribers

## Step 1: Create the project

You need the .NET 10 SDK, Terraform and the AWS CLI, with credentials set up (`aws configure`).

```bash
dotnet new install Amazon.Lambda.Templates
dotnet tool install -g Amazon.Lambda.Tools
dotnet new lambda.EmptyFunction -n FileUpload
cd FileUpload/src/FileUpload
dotnet add package Amazon.Lambda.S3Events
dotnet add package AWSSDK.SimpleNotificationService
mkdir ../../terraform
```

The template also creates a sample test project. Its test expects the sample method, so update or delete it.

## Step 2: Write the Lambda

Replace `Function.cs` in `src/FileUpload` with this.

```csharp
using System.Net;
using System.Text.Json;
using Amazon.Lambda.Core;
using Amazon.Lambda.S3Events;
using Amazon.SimpleNotificationService;

// Converts the incoming JSON event into the C# S3Event object
[assembly: LambdaSerializer(typeof(Amazon.Lambda.Serialization.SystemTextJson.DefaultLambdaJsonSerializer))]

namespace FileUpload;

public class Function
{
    // static = created once and reused while the environment stays warm
    private static readonly AmazonSimpleNotificationServiceClient Sns = new();

    // Value is set by Terraform; fail fast if it is missing
    private readonly string _topicArn =
        Environment.GetEnvironmentVariable("TOPIC_ARN")
        ?? throw new InvalidOperationException("TOPIC_ARN is not set");

    // This method name must match the Terraform "handler" value
    public async Task FunctionHandler(S3Event evt, ILambdaContext context)
    {
        foreach (var record in evt.Records)
        {
            var bucket = record.S3.Bucket.Name;
            // S3 sends the key URL-encoded (a space arrives as +)
            var key = WebUtility.UrlDecode(record.S3.Object.Key);

            var message = JsonSerializer.Serialize(new
            {
                EventType = "FileUploaded",
                Bucket = bucket,
                Key = key,
                record.S3.Object.Size
            });

            // If this throws, Lambda retries the whole event,
            // so subscribers must handle duplicate messages
            await Sns.PublishAsync(_topicArn, message);
            context.Logger.LogInformation($"Published: {bucket}/{key}");
        }
    }
}
```

## Step 3: Build the package

This builds a zip in the Terraform folder. It does not deploy anything; Terraform does that in Step 5.

```bash
# Run from FileUpload/src/FileUpload
dotnet lambda package -c Release -o ../../terraform/FileUpload.zip
```

The zip holds compiled DLLs, not your C# source. Rebuild it after every code change.

## Step 4: Terraform

Save this as `FileUpload/terraform/main.tf`. It creates the Lambda and attaches the S3 event, using your existing bucket, SNS topic and IAM role.

```hcl
provider "aws" {
  region = "ap-south-1"
}

# These already exist; Terraform asks for the values
variable "bucket_name" {}
variable "topic_arn" {}
variable "role_arn" {} # needs CloudWatch logs + sns:Publish

data "aws_caller_identity" "current" {}

# 1. CREATE the Lambda: which C# method to run
# By itself, nothing calls it yet
resource "aws_lambda_function" "upload" {
  function_name    = "FileUploadFn"
  role             = var.role_arn
  runtime          = "dotnet10"
  handler          = "FileUpload::FileUpload.Function::FunctionHandler"
  filename         = "FileUpload.zip"
  source_code_hash = filebase64sha256("FileUpload.zip")
  timeout          = 30
  memory_size      = 512

  environment {
    variables = { TOPIC_ARN = var.topic_arn }
  }
}

# 2. ALLOW: "S3, you may call my Lambda" (the door key)
# Set on the Lambda; does not trigger anything
resource "aws_lambda_permission" "s3" {
  action         = "lambda:InvokeFunction"
  function_name  = aws_lambda_function.upload.function_name
  principal      = "s3.amazonaws.com"
  source_arn     = "arn:aws:s3:::${var.bucket_name}"
  source_account = data.aws_caller_identity.current.account_id
}

# 3. TRIGGER: "when a file arrives, call this Lambda"
# Set on the S3 bucket; needs step 2 first
resource "aws_s3_bucket_notification" "upload" {
  bucket = var.bucket_name

  lambda_function {
    lambda_function_arn = aws_lambda_function.upload.arn
    events              = ["s3:ObjectCreated:*"]
  }

  depends_on = [aws_lambda_permission.s3]
}
```

## Step 5: Deploy

```bash
cd ../../terraform
terraform init    # download the AWS provider (first time)
terraform plan    # preview the changes
terraform apply   # create them; type yes
```

## Step 6: Test

```bash
echo "hello" > test.txt
aws s3 cp test.txt s3://YOUR_BUCKET_NAME/
aws logs tail /aws/lambda/FileUploadFn --follow --region ap-south-1
```

You should see `Published: <bucket>/test.txt`. The SNS topic has no subscribers yet, so add an SQS queue or email subscription to receive the event.

To remove the demo, run `terraform destroy`.

## If it does not work

| Symptom | Check |
| --- | --- |
| No logs at all | S3 notification, Lambda permission, region, prefix or suffix filter |
| Cannot load class or method | Handler string, including upper and lower case |
| `AccessDenied` on publish | `sns:Publish` in the role policy |
| Timeout | Timeout and memory settings, network access if the Lambda is in a VPC |
| Code change not visible | Run Step 3 again, then `terraform apply` |

## Real project practice

- Keep Terraform state in a remote, locked backend such as S3, not on a laptop.
- Run build, `plan`, approval and `apply` from the CI/CD pipeline.
- Alarm on Lambda errors and throttles, and add a failure destination.
- If the Lambda ever writes files, avoid writing to the triggering bucket, or it can loop.

## Lamda function URL ( so we can call Lambda from angular directly)

- **Console (easiest):** Lambda → your function → **Configuration** → **Function URL** → **Create** → choose the auth type → Save. You get:

`https://<id>.lambda-url.ap-south-1.on.aws/`

**Terraform:**
```hcl
resource "aws_lambda_function_url" "api" {
  function_name      = aws_lambda_function.upload.function_name
  authorization_type = "AWS_IAM" # callers must sign requests

  cors {
    allow_origins = ["https://yourapp.com"]
    allow_methods = ["GET", "POST"]
    allow_headers = ["content-type", "authorization"]
  }
}

output "function_url" {
  value = aws_lambda_function_url.api.function_url
}
```

**For a public URL (`NONE`):** the console adds the permissions for you. With CLI or Terraform you must add both <code>lambda:InvokeFunctionUrl</code> and <code>lambda:InvokeFunction</code>, or callers get 403 Forbidden.

**Remember:**
- Your S3 upload function expects an `S3Event`, so it **won't work as a URL endpoint**. Use an HTTP handler, such as the minimal API with `LambdaEventSource.HttpApi`.
- `AWS_IAM` isn't convenient to call from Angular. For user logins, use API Gateway with JWT.

## Interview answer

> S3 sends an ObjectCreated event to Lambda asynchronously. The Lambda publishes to SNS. Terraform defines the handler, permissions and trigger. Delivery can repeat, so consumers are idempotent, and in production failed events go to a failure destination.
