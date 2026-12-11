# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name: SOK KIMHENG**
- **Student ID: e20221601**
- **Learner Lab user name: SOK_KIMHENG**
- **Bucket name: my-bucket-450751884989**
- **Date completed: 12/11/2026**

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?
3. The function uses `LabRole`. Which two permissions does this role need for the function to work?
4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

## Answer

#### 1. From clicking Upload to the log line in CloudWatch

1. **Amazon S3 (console):** Clicking **Upload** sends a `PUT` request to S3. **AWS IAM** checks that you have permission to write to the bucket.
2. **Amazon S3** stores the object and checks the bucket's event notification settings. The `s3:ObjectCreated:Put` event matches the trigger.
3. **S3 → AWS Lambda:** S3 invokes the function **asynchronously** with an event JSON that contains the bucket name, object key, and size. Lambda allows the call because the function's **resource-based policy** permits `s3.amazonaws.com` to invoke it.
4. **AWS Lambda** prepares an execution environment, which is a cold start if none is warm. It loads the code and assumes `LabRole` through **IAM/STS** to get temporary credentials.
5. **Lambda runs the handler** with the event. Anything the code prints or logs goes to the function's output.
6. **Amazon CloudWatch Logs** receives that output in the log group `/aws/lambda/<function-name>`. The log line appears within a few seconds.

**Services involved:** Amazon S3, AWS IAM/STS, AWS Lambda, Amazon CloudWatch Logs.

#### 2. Why only PUT events?

The lab only performs normal uploads, so limiting the trigger to `PUT` makes the function run **exactly once per upload** and for nothing else.

With **All object create events**, the function would also run on:

- **POST**: browser form uploads
- **Copy**: copying objects within S3
- **CompleteMultipartUpload**: large files uploaded in parts

The risk is that if the function writes or copies an object into the **same bucket**, that write triggers the function again. The result is an **infinite recursive loop** that keeps generating invocations and cost.

#### 3. The two permissions `LabRole` needs

1. **CloudWatch Logs write access** (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`), so the function can write its log lines.
2. **S3 read access** (`s3:GetObject`), so the function can read the uploaded object.

> Note: The permission for S3 to _invoke_ the function is not part of `LabRole`. It is in the function's resource-based policy.

#### 4. Who runs the code, and what do you pay for?

**AWS runs the code.** Lambda is **serverless**: AWS provisions, scales, patches, and shuts down the servers automatically. We only provide the code and configuration.

**We pay only for what we use:**

| Service                    | What is billed                                                                               |
| -------------------------- | -------------------------------------------------------------------------------------------- |
| **AWS Lambda**             | Number of requests + execution time (GB-seconds, billed per millisecond); nothing while idle |
| **Amazon S3**              | Storage and requests                                                                         |
| **Amazon CloudWatch Logs** | Log data stored                                                                              |

At lab scale, this usually stays within the **AWS Free Tier**.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
