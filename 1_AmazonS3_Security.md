# Amazon S3 Security

## S3 Object Encryption
- you can encrypt objects in S3 buckets using one of the following methods
  
### Server-Side Encryption --> SSE
- SSE with S3-managed keys (SSE-S3)- enabled by default
- SSE with KMS keys stored in AWS KMS (SSE-KMS)
- Double-layer SSE with KMS keys (DSSE-KMS)
- SSE with Customer provided keys (SSE-C)
- **editing server side encryption type from console, creates a new version of object with updated settings and a new-last modified date**
- SSE-C: you can't use it from AWS console, to prevent accidental cost of SSE-C, you can only do it from CLI (customer side).
  
### 1. Amazon S3 Encryption: SSE-S3
- Encryption using keys handled, managed and owned by AWS
- Encryption type is AES-256
- *must set correct header (to request AWS for encryption) --> "x-amz-server-side-encryption":"AES256"*
- enabled by default for new buckets and new objects
<img width="700" height="200" alt="WhatsApp Image 2026-12-23 at 16 17 45" src="https://github.com/user-attachments/assets/30c3601b-5026-4cb2-ab5a-1431b0430f9d" />

### 2. Amazon S3 Encryption: SSE-KMS
- Encryption using keys handled and managed by AWS KMS (Key Management Service) 
- KMS Advantages: user control + audit/log key usage using CloudTrail(service that logs everything that happens in AWS)
- must set header --> "x-amz-server-side-encryption":"aws:kms"
- to read that file from S3 bucket(after SSE-KMS encryption), it requires "object access + underlying KMS key access" --> hence, high level security
<img width="800" height="300" alt="WhatsApp Image 2026-12-23 at 16 31 53" src="https://github.com/user-attachments/assets/ec5b90fc-4078-41b8-bcb8-5b7cfc9d7112" />

### IMP: SSE-KMS Limitations:     
- you may be impacted by the KMS API calls LIMIT
- when you upload, it calls the *GenerateDataKey* KMS API
- when you download, it calls the *Decrypt* KMS API
- count towards the KMS quota per second(5500, 10000, 30000 req/s based on the region), which can be exhausted
- you can request a quota increase using the Service Quotas Console
<img width="400" height="400" alt="WhatsApp Image 2026-12-23 at 16 42 22" src="https://github.com/user-attachments/assets/b2a65309-fa3f-44e8-a30c-bef0d8b5925f" />

### 3. Amazon S3 Encryption: DSSE-KMS
- use case: if required multi-layer encryption (higher cost and latency than SSE-KMS)
- dual layer encryption using keys handled and managed by AWS KMS
- object is encrypted twice on Server Side: KMS key(1st layer) + S3 Managed key(2nd layer)
- must set header --> "x-amz-server-side-encryption":"aws:kms:dsse"
<img width="800" height="300" alt="WhatsApp Image 2026-12-23 at 16 48 48" src="https://github.com/user-attachments/assets/f1e91b80-7220-46a7-8c6a-e114c04c6650" />

### 4. Amazon S3 Encryption: SSE-C
- key is provided/transfered by customer to AWS for encryption (that's why its SSE)
- SSE using keys fully managed by the customer outside of AWS
- Amazon S3 does NOT store the encryption key you provide,
- Must be HTTPS request
- Encryption key must be provided in HTTPS headers, for every HTTPS request made
<img width="800" height="400" alt="WhatsApp Image 2026-12-23 at 17 02 09" src="https://github.com/user-attachments/assets/4896b261-3b40-45ce-99b5-3c7d2f863774" />

### Client-Side Encryption --> CSE
- easy when use client libraries such as *Amazon S3 Client-Side Encryption library*
- client must encrypt data themselves before sending to Amazon S3
- client must decrypt data themselves when retrieving from Amazon S3
- customer fully manages the keys and encryption cycle
<img width="800" height="400" alt="WhatsApp Image 2026-12-23 at 17 08 21" src="https://github.com/user-attachments/assets/9b20cd45-d015-40f7-b0eb-fb8ead8e5ea3" />

### Amazon S3- Encryption In-Transit (SSL/TLS)
- encryption in flight is also called SSL/TLS
- Amazon S3 exposes two endpoints (ports):

      - HTTP endpoint: non Encrypted
      - HTTPS endpoint: encryption in flight
- HTTPS is recommended, and HTTPS is mandatory for SSE-C

### Amazon S3- Force Encryption In-Transit --> aws:SecureTransport
- use a bucket policy to deny http (aws:SecureTransport == false means http)
<img width="700" height="300" alt="WhatsApp Image 2026-12-23 at 17 24 47" src="https://github.com/user-attachments/assets/ac9be4a3-ec88-4bb5-afb6-06e071867375" />

### Amazon S3- Default Encryption Vs Bucket Policies
- SSE-S3 is automatically applied to new objects stored in S3 buckets
- optionally, you can *force-Encryption* using bucket policies and refuse any API call to PUT, POST, etc an S3 object without encryption headers.
- **NOTE: Bucket policies are evaluated before "Default Encryption".**
<img width="700" height="300" alt="WhatsApp Image 2026-12-23 at 19 01 14" src="https://github.com/user-attachments/assets/e844a7f2-9c76-4713-88be-1206b20e48e2" />
- in 2nd ex: you want SSE-C, if no SSE-C, so DENY action, something like that.

## **VERY IMPORTANT:** Amazon S3- CORS
### What is CORS ??
## Core Concept
* **CORS** is a **browser-enforced** mechanism letting a page from one origin access resources on another.
* Blocked unless the **target origin** returns matching CORS headers (e.g., `Access-Control-Allow-Origin`).
* **Origin** = `scheme + host + port` (defaults: `80` HTTP, `443` HTTPS).
* `http://example.com/app1` vs `http://example.com/app2` → **Same origin** (path only differs).
* `http://www.example.com` vs `http://other.example.com` → **Cross-origin** (host differs; scheme/port differences also count).

## Preflight Flow
```mermaid
sequenceDiagram
    participant B as Browser
    participant O as Origin<br/>(example.com)
    participant T as Target<br/>(other.com)

    B->>O: HTTPS Request
    O-->>B: Page loaded
    B->>T: OPTIONS / (Origin: [https://www.example.com](https://www.example.com))
    T-->>B: Allow-Origin + Allow-Methods (GET, PUT, DELETE)
    B->>T: Actual Request (GET / PUT / DELETE)
    T-->>B: Response allowed by browser
```
* Triggered before non-simple requests (e.g., `PUT`, `DELETE`, custom headers).

## S3 Cross-Bucket Pattern
```mermaid
sequenceDiagram
    participant B as Browser
    participant H as my-bucket-html
    participant A as my-bucket-assets (CORS)

    B->>H: GET /index.html
    H-->>B: index.html
    B->>A: GET /images/coffee.jpg<br/>Origin: [http://my-bucket-html.s3-website.us-west-2.amazonaws.com](http://my-bucket-html.s3-website.us-west-2.amazonaws.com)
    A-->>B: coffee.jpg + Access-Control-Allow-Origin
```
* Configure CORS on the **target/assets bucket** (`my-bucket-assets`), not `my-bucket-html`.
* Allow an exact origin (preferred) or `*` (all origins).
* S3 Console JSON *(verify syntax/limits in AWS docs)*:
  ```json
  [
    {
      "AllowedOrigins": ["[http://my-bucket-html.s3-website.us-west-2.amazonaws.com](http://my-bucket-html.s3-website.us-west-2.amazonaws.com)"],
      "AllowedMethods": ["GET", "PUT"],
      "AllowedHeaders": ["*"]
    }
  ]
  ```

## Exam Traps
```mermaid
flowchart LR
    R["S3 Request"] --> P{"IAM / Bucket Policy<br/>allows?"}
    P -- No --> D["403 Denied<br/>(not CORS)"]
    P -- Yes --> C{"Cross-origin<br/>in browser?"}
    C -- No --> OK1["Allowed"]
    C -- Yes --> H{"Target CORS<br/>matches?"}
    H -- Yes --> OK2["Allowed"]
    H -- No --> E["CORS Error"]
```
* **CORS ≠ Authorization:** IAM/bucket policies grant access; CORS only tells browsers to allow cross-origin usage.
* **Bucket placement:** Always on the bucket **being requested**, never the site-hosting bucket.
* **Browser only:** `curl`/CLI work without CORS; only browsers enforce it.
* **Exact match:** `scheme + host + port` must match with no trailing slash.
* **Least privilege:** Prefer specific origin over `*` unless assets are intentionally public.

## Amazon S3- MFA Delete
- Extra protection against permanent deletion of specific object versions.
- can be enabled under bucket versioning setting, but only enabled using CLI, after it you can delete objects using CLI only or disable MFA first from CLI to delete the object.
* **Priority:** Level A | **Domain:** Design Secure Architectures (30%)

### Core Concept
* **MFA Delete:** Requires a code from an MFA device (e.g., Google Authenticator or hardware MFA device) before critical S3 operations.
* **Prerequisite:** **S3 Versioning** must be enabled on the bucket.
* **Root only:** Only the **bucket owner (root account)** can enable/disable MFA Delete (and permanently delete object versions).

### MFA Required vs. Not Required
| Operation | MFA Required? |
| :--- | :---: |
| Permanently delete an object version | **Yes** |
| Suspend Versioning on the bucket | **Yes** |
| Enable Versioning | **No** |
| List deleted versions | **No** |

## Amazon S3- Access log
* **Priority:** Level A | **Domain:** Design Secure Architectures (30%)

### Core Concept
* **Purpose:** Audit "log all" access to S3 buckets.
* **Scope:** Logs every request made to a bucket from any account, authorized or denied—to another S3 bucket.
* **Analysis:** Log data can be analyzed with data analysis tools, like Amazon Athena.
* **Region rule:** Target logging bucket must be in the **same AWS Region**.
* **Specific Log format:** https://docs.aws.amazon.com/AmazonS3/latest/userguide/LogFormat.html

```mermaid
flowchart LR
    U["User"] <-->|"requests"| B["My-bucket"]
    B -->|"Log all requests"| L["Logging Bucket"]
```

### IMP: Logging Loop Warning
* **Never** set the logging bucket = the monitored bucket.
* Creates a **logging loop** → exponential bucket growth.

```mermaid
flowchart LR
    U["User"] -->|"PutObject"| B["App Bucket & Logging Bucket"]
    B -->|"Logging loop"| B
```
- log object key fromat: *[destination prefix][yyyy]-[mm]-[dd]-[hh]-[mm]-[ss]-[unique string], for example: 2026-12-28-10-12-55-[unique string]*
  
## Amazon S3: Pre-Signed URLs
* **Priority:** Level A | **Domain:** Design Secure Architectures (30%)

### Core Concept
* **Generate via:** S3 Console, AWS CLI, or SDK.
* **Permissions:** Recipients inherit the **generating user's permissions** for `GET` / `PUT`.
* **Action:** Anyone can access the object with the pre-signed URL until it expires, even if the bucket, and object are private.

| Method | Expiration |
| :--- | :--- |
| **S3 Console** | 1 min – 720 mins (12 hrs) |
| **AWS CLI** (`--expires-in`) | Default `3600` s · Max `604800` s (168 hrs / 7 days) |

### Use Cases
* Logged-in users downloading premium video from a private bucket.
* Dynamic downloads for an ever-changing user list.
* Temporary upload to a specific location in a bucket.

### Flow
```mermaid
sequenceDiagram
    participant O as Owner
    participant B as S3 Bucket (Private)
    participant U as User

    O->>B: Generate pre-signed URL
    B-->>O: Pre-signed URL
    O->>U: Share URL
    U->>B: Request using URL
    B-->>U: Object access
```

## Amazon S3- Glacier Vault Lock & Object Lock
* **Priority:** Level A | **Domain:** Design Secure Architectures (30%)

### S3 Glacier Vault Lock
* **Model:** WORM (Write Once Read Many).
* **How it works:** Attach a **Vault Lock Policy** → lock it for future edits (cannot be changed or deleted; objects can't be deleted).
* **Use case:** Compliance and data retention.
* object can never be deleted by anyone(even Admin, aws, etc). used to keep legal docs.

### S3 Object Lock
* **Prerequisite:** **S3 Versioning** must be enabled.
* **Model:** WORM — blocks object version deletion for a specified period.

| Retention Mode | Overwrite / Delete | Modify Lock / Retention |
| :--- | :--- | :--- |
| **Compliance** | Blocked for **all users (incl. root)** | Mode can't change; period can't be shortened |
| **Governance** | Blocked for **most users** | Allowed only with **special permissions** |

* **Retention Period:** Fixed protection window; **can be extended**.
* **Legal Hold:** Indefinite protection, independent of retention period; freely added/removed via `s3:PutObjectLegalHold` IAM permission.

## Amazon S3- Access Points
* **Priority:** Level A | **Domain:** Design Secure Architectures (30%)

### Core Concept
* **Purpose:** Simplify S3 bucket security management at scale.
* **Each Access Point has:**
  * Its own **DNS name** (`Internet Origin` or `VPC Origin`).
  * Its own **Access Point Policy** (similar to a bucket policy).

```mermaid
flowchart LR
    F["Users (Finance)"] -->|"R/W /finance"| FAP["Finance Access Point"]
    S["Users (Sales)"] -->|"R/W /sales"| SAP["Sales Access Point"]
    A["Users (Analytics)"] -->|"R entire bucket"| AAP["Analytics Access Point"]
    FAP --> PF["/finance/..."]
    SAP --> PS["/sales/..."]
    AAP --> PF
    AAP --> PS
    subgraph B["S3 Bucket (Simple Bucket Policy)"]
        PF
        PS
    end
```

### VPC Origin
* Restrict Access Point access to originate **only from inside the VPC**.
* Requires a **VPC Endpoint** (**Gateway** or **Interface** Endpoint).
* **VPC Endpoint Policy** must allow access to **both** the target bucket and the Access Point.

```mermaid
flowchart LR
    subgraph VPC["VPC"]
        EC2["EC2 Instance"] --> VPCE["VPC Endpoint<br/>(Endpoint Policy)"]
    end
    VPCE --> AP["Access Point — VPC Origin<br/>(Access Point Policy)"]
    AP --> S3["S3 Bucket<br/>(Bucket Policy)"]
```

**VPC Endpoint Policy (from slide):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Principal": "*",
      "Action": ["s3:GetObject"],
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::awsexamplebucket1/*",
        "arn:aws:s3:us-west-2:123456789012:accesspoint/example-vpc-ap/object/*"
      ]
    }
  ]
}
```

## S3- Multi-Region Access Point
* **Priority:** Level A | **Domain:** Design Resilient Architectures (26%)

### Core Concept
* **Global endpoint:** Spans S3 buckets across multiple AWS Regions.
* **Dynamic routing:** Sends requests to the nearest bucket (lowest latency).
* **Buckets:** can have one buckets per AWS region.
* **Bi-directional replication:** Keeps data synced across Regions.
* **Failover controls:** Shift traffic across Regions within minutes (**Active-Active** or **Active-Passive**).

### Routing Architecture
<img width="800" height="500" alt="WhatsApp Image 2026-12-30 at 15 50 09" src="https://github.com/user-attachments/assets/66290a94-e348-49cd-82a5-bbb1f80027a6" />

### Failover Controls (Active/Passive)
* Works with **Active-Active** or **Active-Passive** setups.

```mermaid
flowchart LR
    App["Application"] -->|"request S3 object"| MRAP["S3 Multi-Region<br/>Access Point"]
    MRAP -.->|"X Regional traffic disruption"| A["us-east-1<br/>(Selected Active)"]
    MRAP -->|"Failover initiated"| P["eu-west-1<br/>(Selected Passive)"]
    A <-->|"Bi-directional CRR"| P
```

## S3- Object Lambda
* **Priority:** Level A | **Domain:** Design High-Performing Architectures (24%)
### Core Concept
* *Its another usecase of s3 access point*
* Uses **AWS Lambda** functions to modify objects **before** retrieval by the caller application.
* Needs only **one S3 bucket**, layered with a supporting **S3 Access Point** and **S3 Object Lambda Access Points**.

### Use Cases
* Redact **PII (Personally Identifiable Information)** for analytics or non-production environments.
* Convert data formats (e.g., `XML` → `JSON`).
* *Cool use-case* Resize/watermark images on the fly using caller-specific details (e.g., requesting user).

### Architecture
<img width="650" height="650" alt="WhatsApp Image 2026-12-30 at 16 23 19" src="https://github.com/user-attachments/assets/4cfaa75a-51a1-4f0c-897d-d1fef93aa32a" />

