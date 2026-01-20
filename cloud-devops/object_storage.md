# Object Storage Guide (S3 & Blob)

Infinite, cheap, key-value storage for the web.

## 1. Introduction
*   **Block Storage (EBS)**: Like a Hard Drive. Formatted with Filesystem (ext4). Good for OS/Databases. Expensive ($0.10/GB).
*   **Object Storage (S3)**: Like a Key-Value Store. No format. `Put("key", data)`, `Get("key")`. Cheap ($0.023/GB). Infinite scale.

## 2. Core Concepts
*   **Bucket**: The top-level container (Global Namespace). Unique URL (`s3://my-bucket`).
*   **Object**: The file itself.
*   **Key**: The path (`images/2024/logo.png`). S3 is flat; folders are an illusion created by `/`.
*   **Metadata**: Key-value pairs attached to object (`ContentType: aimage/png`, `CacheControl: max-age=3600`).

## 3. Storage Classes (Cost Optimization)
Why pay full price for logs accessed once a year?

1.  **Standard**: Hot data. Millisecond access. ($0.023/GB).
2.  **Infrequent Access (IA)**: Data accessed once a month. Cheaper storage, higher retrieval cost.
3.  **Glacier**: Cold Archive. Data accessed once a year. Cheapest ($0.004/GB). Retrieval takes minutes/hours.
4.  **Intelligent Tiering**: AI automatically moves objects between classes based on access patterns.

## 4. Advanced Features

### Multipart Upload
*   **Problem**: Uploading a 5GB file fails at 99%. Retry = restart from 0%.
*   **Solution**: Break 5GB into 100 x 50MB parts. Upload in parallel. If Part 50 fails, retry only Part 50.
*   **Performance**: Massive throughput increase.

### Signed URLs (Presign)
*   **Scenario**: Users upload Profile Pics. You don't want traffic passing through your backend (expensive bandwidth).
*   **Flow**:
    1.  User -> Backend ("I want to upload `me.jpg`").
    2.  Backend -> S3 (Generate `PresignedUrl` with `PutObject` permission valid for 5 mins).
    3.  Backend -> User (Returns URL).
    4.  User -> S3 (Direct Upload via URL).
    *   **Benefit**: Serverless, Scalable, Secure.

### CDN Integration (CloudFront)
*   S3 is in "us-east-1". User is in London. Latency = 100ms.
*   **CDN**: Caches S3 content at the "Edge" (London data center).
*   **Result**: User downloads from London. Latency = 10ms.

## 5. Consistency Model
*   **Strong Consistency**: Write a new object -> Perform a Read immediately -> You receive the new object (Guaranteed).
*   *Note*: Historically S3 was Eventual Consistency, but is now Strong.

## Glossary
*   **Bucket**: Container for objects.
*   **CDN**: Content Delivery Network.
*   **Multipart Upload**: Uploading a single object as a set of parts.
*   **Signed URL**: A URL granting temporary access to a specific S3 object.
