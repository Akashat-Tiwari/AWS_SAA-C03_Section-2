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

## Amazon S3- CORS
### What is CORS ??
### Core Concept
**CORS (Cross-Origin Resource Sharing)** is a **browser-enforced** mechanism that controls whether a web page from one origin can access resources on another. Without matching CORS headers (e.g., `Access-Control-Allow-Origin`) from the **target origin**, the browser blocks the response.

* **Origin** = `scheme + host + port` (defaults: `80` HTTP, `443` HTTPS).
* **Same vs. cross-origin:**
  * `http://example.com/app1` vs `http://example.com/app2` → **Same** (path only differs)
  * `http://www.example.com` vs `http://other.example.com` → **Different** (host differs)
  * Any mismatch in scheme (`http` vs `https`) or port also makes it cross-origin.

## How Preflight Works

```mermaid
sequenceDiagram
    participant Origin as Origin Server<br/>([https://www.example.com](https://www.example.com))
    participant Browser as Web Browser
    participant Target as Cross-Origin Server<br/>([https://www.other.com](https://www.other.com))

    Browser->>Origin: HTTPS Request
    Origin-->>Browser: Web page loaded

    Note over Browser,Target: Preflight check (for non-simple requests)
    Browser->>Target: OPTIONS /<br/>Host: [www.other.com](https://www.other.com)<br/>Origin: [https://www.example.com](https://www.example.com)
    Target-->>Browser: Access-Control-Allow-Origin: [https://www.example.com](https://www.example.com)<br/>Access-Control-Allow-Methods: GET, PUT, DELETE

    Browser->>Target: Actual Request (e.g., GET / or PUT /)<br/>Origin: [https://www.example.com](https://www.example.com)
    Target-->>Browser: Response (allowed by browser)
```

* Browsers trigger the `OPTIONS` preflight for non-simple requests (e.g., `PUT`/`DELETE` or custom headers), verify the returned CORS headers, and then send the actual request.

## S3 Cross-Bucket Pattern

```mermaid
sequenceDiagram
    participant Browser as Web Browser
    participant HTML as my-bucket-html<br/>(Static Website)
    participant Assets as my-bucket-assets<br/>(Static Website + CORS)

    Browser->>HTML: GET /index.html<br/>Host: my-bucket-html.s3-website.us-west-2.amazonaws.com
    HTML-->>Browser: index.html

    Browser->>Assets: GET /images/coffee.jpg<br/>Host: my-bucket-assets.s3-website.us-west-2.amazonaws.com<br/>Origin: [http://my-bucket-html.s3-website.us-west-2.amazonaws.com](http://my-bucket-html.s3-website.us-west-2.amazonaws.com)
    Assets-->>Browser: coffee.jpg +<br/>Access-Control-Allow-Origin:<br/>[http://my-bucket-html.s3-website.us-west-2.amazonaws.com](http://my-bucket-html.s3-website.us-west-2.amazonaws.com)
```

* Configure CORS **on `my-bucket-assets` (the bucket serving the asset)**, not `my-bucket-html`.
* Allow either the exact origin (`http://my-bucket-html.s3-website.us-west-2.amazonaws.com`) or `*` for all origins.

**S3 Console JSON (`my-bucket-assets` → Permissions → CORS):**
```json
[
  {
    "AllowedOrigins": ["[http://my-bucket-html.s3-website.us-west-2.amazonaws.com](http://my-bucket-html.s3-website.us-west-2.amazonaws.com)"],
    "AllowedMethods": ["GET", "PUT"],
    "AllowedHeaders": ["*"]
  }
]
```


## Exam Decision Flow & Traps

```mermaid
flowchart TD
    A["Request to S3 Target Bucket"] --> B{"IAM / Bucket Policy<br/>allows access?"}
    B -- No --> X["403 Access Denied<br/>(CORS cannot fix this)"]
    B -- Yes --> C{"From a web browser<br/>& cross-origin?"}
    C -- No --> OK1["Allowed<br/>(e.g., curl, CLI, same-origin)"]
    C -- Yes --> D{"Target bucket CORS<br/>matches Origin & Method?"}
    D -- Yes --> OK2["Allowed by Browser"]
    D -- No --> X2["Blocked by Browser<br/>(CORS Error)"]
```

| Scenario / Trap | Key Takeaway |
| :--- | :--- |
| Which bucket gets CORS? | The **target/assets bucket**, never the bucket hosting the webpage. |
| CORS vs. IAM / Bucket Policy | CORS **does not grant access**. IAM/bucket policies authorize S3 requests; CORS only tells browsers to allow cross-origin usage. |
| Works in `curl`, fails in browser | Normal when CORS is missing—only web browsers enforce CORS. |
| Rule ignored despite setup | Origin must match `scheme + host + port` exactly (no trailing slash). |
| `*` vs. specific origin | Use a specific origin for least privilege; use `*` only for intentionally public assets. |




