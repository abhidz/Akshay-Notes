# 2. KMS and Envelope Encryption

## Problem
Data sits in S3, RDS, DynamoDB; secrets in Secrets Manager. A stolen disk or backup must not be readable, so it is encrypted. But **where does the key live and who can use it?**
- Key next to the data: a thief takes both.
- Key in code: same problem as a hardcoded password.

## Solution: AWS KMS (Key Management Service)
KMS **creates and holds keys**; the key **never leaves KMS in plain form**. You don't take the key, you ask KMS to encrypt/decrypt, and IAM decides who may ask.
- Called **KMS keys** (older name: CMK).
- Access: **IAM policies + key policy**.
- **CloudTrail logs every use** (who decrypted what, when).
- Backed by hardware security modules (HSMs).
- **Automatic rotation** available (yearly for customer-managed keys).

## Key types
| Type | Managed by | Cost | Use |
|---|---|---|---|
| **AWS owned key** | AWS, invisible | Free | Default for some services |
| **AWS managed key** (`aws/s3`, `aws/rds`) | AWS creates and rotates | Free | Easy default; policy not editable |
| **Customer managed key** | You: policy, rotation, disable, delete | ~$1/month | Control, audit, compliance, cross-account |

Rule: use a customer managed key when you need control (separate access, audit, compliance, cross-account); otherwise the AWS managed key is enough.

## Limit that leads to envelope encryption
KMS `Encrypt` handles only **4 KB** directly. A 2 GB file can't be sent, and shipping big data to KMS would be slow.

## Envelope encryption
Two keys:
- **Data key**: encrypts the real data (fast, local).
- **KMS key**: encrypts only the *data key*.

```
Encrypt:
 1. App asks KMS: GenerateDataKey
 2. KMS returns: plaintext data key + the same key encrypted by the KMS key
 3. App encrypts the file locally with the plaintext data key
 4. App DISCARDS the plaintext key from memory
 5. App stores [encrypted file] + [encrypted data key] together

Decrypt:
 1. App sends the encrypted data key to KMS: Decrypt
 2. KMS (checks IAM) returns the plaintext data key
 3. App decrypts the file locally, discards the key
```
Analogy: a locked box (data key) whose key is stored inside a safe (KMS). Store the box and the *locked* key together; only someone who can open the safe can unlock the box.

### Why
| Reason | Detail |
|---|---|
| Size | Bulk data encrypted locally; no 4 KB limit |
| Speed | Only a tiny key goes to KMS |
| Security | Master key never leaves KMS |
| Easy re-key | Re-encrypt small data keys, not all the data |

## AWS services do it for you
| Service | How |
|---|---|
| **S3** | SSE-S3 (S3-managed), **SSE-KMS** (your KMS key), SSE-C (customer-provided key) |
| **RDS / EBS / DynamoDB** | Tick "encrypt", choose a KMS key; envelope encryption internally |
| **Secrets Manager** | Every secret encrypted with a KMS key |

For SSE-KMS each upload gets its own data key; the object is stored with its encrypted data key.

## C#: encrypt a small value directly (under 4 KB)
```csharp
var kms = new AmazonKeyManagementServiceClient();   // Task Role credentials

var enc = await kms.EncryptAsync(new EncryptRequest
{
    KeyId = "alias/orders-key",
    Plaintext = new MemoryStream(Encoding.UTF8.GetBytes("card-token-123"))
});
byte[] cipher = enc.CiphertextBlob.ToArray();

var dec = await kms.DecryptAsync(new DecryptRequest { CiphertextBlob = new MemoryStream(cipher) });
string text = Encoding.UTF8.GetString(dec.Plaintext.ToArray());
```
For big data: `GenerateDataKeyAsync` + local AES, or the **AWS Encryption SDK** which implements envelope encryption.

## Classic trap: SSE-KMS needs two permissions
To read an SSE-KMS object the caller needs **both** `s3:GetObject` **and** `kms:Decrypt` on the key.
```
GetObject -> S3 finds object + encrypted data key
          -> S3 asks KMS to decrypt the data key, as the caller
          -> no kms:Decrypt -> AccessDenied
```
- Uploads need `kms:GenerateDataKey` (not `kms:Decrypt`).
- Permission can come from the IAM policy, the key policy, or both; cross-account users: check the key policy first.

## Cost and throttling
Per key per month + per 10,000 API calls; per-second request limits. S3 **Bucket Keys** cut KMS calls for SSE-KMS buckets.

## Interview line
"KMS holds master keys and never releases them. For big data I use envelope encryption: KMS generates a data key, I encrypt locally, store the encrypted data key beside the data, and KMS decrypts it later under IAM control. Most AWS services do this with a KMS key, and CloudTrail audits every use."

---
# Interview Q&A

**Q1. What is envelope encryption and why?**
Encrypt data with a data key, encrypt the data key with a KMS key, store both together. Avoids the 4 KB limit, keeps bulk data local and fast, master key never leaves KMS, re-keying is cheap.

**Q2. AWS managed key vs customer managed key?**
AWS managed: free, automatic, policy not editable. Customer managed: you control policy, rotation, disabling, cross-account sharing, audit.

**Q3. User has `s3:GetObject` on an SSE-KMS bucket but gets AccessDenied. Why?**
Missing `kms:Decrypt` on the key (S3 decrypts the data key on the caller's behalf).

**Q4. What permission do uploads to an SSE-KMS bucket need?**
`kms:GenerateDataKey` (plus `s3:PutObject`).

**Q5. Where is the KMS key stored; can you export it?**
In KMS (HSM-backed); it cannot be exported in plain form.

**Q6. How do you know who decrypted data?**
CloudTrail logs every KMS call.

**Q7. SSE-S3 vs SSE-KMS?**
SSE-S3: S3 manages keys, no extra control. SSE-KMS: your key, IAM/key-policy control, CloudTrail audit; costs per KMS call (use Bucket Keys).
