# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

Copy this template to `cc-lab-YOUR_ID/lab3-challenge/README.md` in your own repository. Follow [the challenge](lab3-challenge.md). Put your screenshots in `lab3-challenge/images/` and your policy in `lab3-challenge/bucket-policy.json`.

- **Student name: SOK KIMHENG**
- **Student ID: e20221601**
- **Learner Lab user name: SOK_KIMHENG**
- **Bucket name: clab-datastore-450751884989**
- **Date completed: 12/12/2026**

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

```json
    "Resource": "arn:aws:s3:::clab-datastore-450751884989/public/*"
```

Cuz of this line i can set the limit public access from another on the broswer request that they can access everything only in folder public/, it will access denied for another directory.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Answer

1. You turned off parts of **Block Public Access** for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?
2. What is a **noncurrent version**? Give an example from your own test.
3. Why move noncurrent versions to S3 Standard-IA instead of deleting them?

## Questions

### 1. Why was Block Public Access turned off, and why are the objects outside `public/` still safe?

Block Public Access is a safety setting that overrides bucket policies and ACLs. While it is on, S3 rejects any bucket policy that grants public access, so my policy for `public/*` could not take effect. I turned off the setting that blocks public bucket policies so the policy could work.

The objects outside `public/` are still private because:

- The policy only allows `s3:GetObject` on `arn:aws:s3:::BUCKET_NAME/public/*`.
- S3 denies access by default, so anything outside that prefix has no rule allowing anonymous access.
- The policy does not grant `s3:ListBucket`, so outsiders cannot list the bucket contents.

My test confirmed this: `public/index.html` loaded in the browser, while a file at the bucket root returned **AccessDenied**.

### 2. What is a noncurrent version?

When versioning is enabled, overwriting an object does not replace it. S3 keeps the old copy and makes the new upload the **current** version. Every older copy becomes a **noncurrent version**.

**Example from my test:** I uploaded `public/index.html`, then edited it and uploaded it again. The second upload became the current version, and the first upload became a noncurrent version. Both were visible with **Show versions** turned on.

### 3. Why move noncurrent versions to S3 Standard-IA instead of deleting them?

- Old versions are still useful: the content team can restore a page after a mistake or compare changes. Deleting them would lose that history.
- Old versions are rarely accessed, so paying S3 Standard prices for them is wasteful.
- Standard-IA has a lower storage cost per GB, so moving them after 30 days reduces cost while keeping them recoverable.
- The trade-off is a small retrieval fee and a 30-day minimum storage charge, which is acceptable for data that is rarely read.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] All object versions deleted and the bucket deleted.
