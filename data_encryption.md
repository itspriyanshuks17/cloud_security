# Data Encryption in Cloud Security

## Overview
Data encryption is the process of converting readable data (plaintext) into an unreadable format (ciphertext) using cryptographic algorithms and keys. It ensures that only authorized parties with the correct key can decrypt and read the original data.

---

## Core Concepts

### Definition

**Encryption** is the process of transforming plaintext into ciphertext using an encryption algorithm and a key.

**Decryption** is the reverse process of converting ciphertext back into plaintext using the same or corresponding key.

**Re-encryption (Envelope Encryption)** is the process of encrypting an already encrypted data by changing the encryption key.

---

## Basic Encryption Workflow

### General Encryption Process

```
Plaintext (Original Data)
    ↓
Encryption Algorithm + Encryption Key
    ↓
Ciphertext (Encrypted Data)
    ↓ (Transmitted/Stored Securely)
Ciphertext
    ↓
Decryption Algorithm + Decryption Key
    ↓
Plaintext (Original Data)

Example:
"Hello World" + AES-256 Key → "X#@$%^&*()" → Decrypt → "Hello World"
```

---

## Types of Encryption Keys

### 1. Symmetric Encryption (Secret Key Encryption)

#### Definition
Both encryption and decryption use the same secret key. The key must be kept confidential and shared securely between sender and receiver.

#### Characteristics
- ✅ **Fast**: Quick encryption/decryption
- ✅ **Efficient**: Low computational overhead
- ❌ **Key Management**: Both parties need same key
- ❌ **Scalability**: Difficult for many parties
- ✅ **Smaller Key Size**: 128-256 bits common

#### Common Algorithms
- **AES (Advanced Encryption Standard)**: Industry standard, 128/192/256 bits
- **3DES**: Legacy, slower, 168 bits
- **ChaCha20**: Modern, faster alternative
- **Blowfish**: Older, still used, 128 bits

#### Symmetric Key Workflow

```
Sender (Alice)                          Receiver (Bob)
    │                                        │
    ├─ Plaintext: "Transfer $1000"         │
    ├─ Shared Secret Key: "ABC123XYZ"      ├─ Has same key: "ABC123XYZ"
    ├─ Encrypt with AES-256                │
    │                                        │
    └─ Ciphertext: "#$@!%^&*()" ──────────→ │
                                             ├─ Decrypt with AES-256
                                             └─ Plaintext: "Transfer $1000"

Challenge: How to safely share the secret key?
```

#### Use Cases
- Database encryption at rest
- File/folder encryption
- Backup encryption
- Local data protection

---

### 2. Asymmetric Encryption (Public Key Encryption)

#### Definition
Uses a pair of keys: a public key (shared openly) for encryption and a private key (kept secret) for decryption. Data encrypted with public key can only be decrypted with private key.

#### Characteristics
- ✅ **No Key Sharing Problem**: Public key can be shared freely
- ✅ **Authentication**: Can verify sender identity
- ❌ **Slow**: Computationally intensive
- ❌ **Larger Key Size**: 2048-4096 bits common
- ✅ **Scalable**: Works well for many parties

#### Common Algorithms
- **RSA**: Most widely used, based on prime factorization
- **ECC (Elliptic Curve Cryptography)**: Smaller keys, same security
- **Diffie-Hellman**: Key agreement protocol
- **DSA**: Digital signature algorithm

#### Asymmetric Key Workflow

```
Sender (Alice)                          Receiver (Bob)
    │                                        │
    ├─ Plaintext: "Secret message"        ├─ Key Pair:
    ├─ Get Bob's Public Key (shared)      │  ├─ Public Key: ABC123 (shared with all)
    ├─ Encrypt with Public Key            │  └─ Private Key: XYZ789 (secret, kept safe)
    │                                        │
    └─ Ciphertext: "#$@!%^&*()" ──────────→ │
                                             ├─ Decrypt with Private Key
                                             └─ Plaintext: "Secret message"

Advantage: No need to share secret key!
```

#### Use Cases
- HTTPS/SSL certificates
- Digital signatures
- Email encryption (PGP)
- API authentication
- Public key infrastructure (PKI)

---

### 3. Hybrid Encryption (Best of Both)

#### Concept
Combines symmetric and asymmetric encryption:
1. Use asymmetric encryption to securely exchange a symmetric key
2. Use symmetric encryption for the actual data

#### Workflow

```
Step 1: Exchange Keys (Asymmetric)
Alice                                    Bob
  │                                       │
  ├─ Generate random session key         │
  ├─ Get Bob's public key               │
  ├─ Encrypt session key with public key │
  │                                       │
  └─ Send encrypted session key ────────→ ├─ Decrypt with private key
                                         └─ Now both have session key

Step 2: Exchange Data (Symmetric)
Alice                                    Bob
  │                                       │
  ├─ Plaintext: Important message       │
  ├─ Encrypt with session key (AES)     │
  │                                       │
  └─ Send encrypted message ────────────→ ├─ Decrypt with session key (AES)
                                         └─ Read plaintext
```

#### Advantages
- ✅ **Security**: Asymmetric encryption for key exchange
- ✅ **Performance**: Symmetric encryption for data
- ✅ **Scalability**: Works for any number of parties
- ✅ **Efficiency**: Fast and secure

---

## Types of Data Encryption (By Location)

### 1. Server-Side Encryption (SSE)

#### Definition
Data is encrypted on the server before being stored. The cloud provider manages encryption and decryption.

#### Workflow

```
Client                          Cloud Server
  │                                 │
  └─ Upload plaintext data ────────→ ├─ Receive plaintext
                                     ├─ Encrypt with key (stored on server)
                                     ├─ Store ciphertext
                                     └─ Return success
                                     
Later:
  ┌─ Request data ────────────────→ ├─ Retrieve ciphertext
  │                                 ├─ Decrypt with key
  │                                 ├─ Return plaintext
  └─ Receive plaintext ←────────────┘
```

#### Key Management Options

**a) Server-Managed Keys (SSE-S3, SSE-Service)**
```
Provider Manages:
├─ Generate encryption keys
├─ Store keys (in secure vault)
├─ Handle encryption/decryption
└─ Key rotation

Pros: ✅ Easy, no customer management
Cons: ❌ Provider has access to keys
```

**b) Customer-Managed Keys (SSE-KMS)**
```
Customer Controls:
├─ Generate keys outside cloud
├─ Store keys in Key Management Service (KMS)
├─ Specify who can use keys
├─ Rotate keys as needed

Example: AWS KMS, Azure Key Vault, Google Cloud KMS

Pros: ✅ Customer controls keys
Cons: ❌ More management, key recovery risk
```

**c) Customer-Provided Keys (SSE-C)**
```
Customer Provides:
├─ Supply key with each API request
├─ Server encrypts with provided key
├─ Server does not store key
├─ Customer stores key separately

Pros: ✅ Full customer control
Cons: ❌ Must manage key, no recovery
```

#### Server-Side Encryption Types

| Type | Who Manages Key | Who Has Access | Best For |
|------|-----------------|-----------------|----------|
| **SSE-S3** | AWS/Provider | Provider and authorized users | Non-sensitive data |
| **SSE-KMS** | Customer (via KMS) | Customer controls access | Sensitive, regulated data |
| **SSE-C** | Customer | Only if customer provides key | Maximum customer control |

#### When to Use
- ✅ Compliance requirements (HIPAA, PCI-DSS)
- ✅ Sensitive business data
- ✅ Regular backups
- ✅ Ease of management

---

### 2. Client-Side Encryption (CSE)

#### Definition
Data is encrypted on the client side (user's device) before being sent to the server. The server never sees plaintext data.

#### Workflow

```
Client                          Cloud Server
  │                                 │
  ├─ Plaintext data                │
  ├─ Encrypt locally (with key)    │
  ├─ Generate ciphertext          │
  │                                 │
  └─ Upload ciphertext ───────────→ ├─ Receive ciphertext
                                     ├─ Store ciphertext (no decryption)
                                     └─ Return success
                                     
Later:
  ├─ Request data ────────────────→ ├─ Retrieve ciphertext
  │                                 ├─ Return ciphertext (no decryption)
  ← Receive ciphertext ─────────────┤
  │
  ├─ Decrypt locally (with key)
  └─ Read plaintext
```

#### Key Management
```
Customer Responsibility:
├─ Generate and manage encryption keys
├─ Store keys securely (never send to server)
├─ Handle key rotation
├─ Manage key recovery/backup

Server Cannot:
├─ Decrypt data
├─ Access keys
├─ See plaintext content
```

#### When to Use
- ✅ Maximum security/privacy
- ✅ End-to-end encryption needed
- ✅ Zero-knowledge requirement
- ✅ Untrusted server environment
- ✅ Healthcare/legal documents

#### Advantages & Disadvantages

| Aspect | Client-Side | Server-Side |
|--------|------------|------------|
| **Security** | Very High | High |
| **Server Access** | No plaintext | Server can access |
| **Key Management** | Customer | Provider or Customer |
| **Performance** | Lower (client side) | Higher (offloaded) |
| **Functionality** | Limited (can't search) | Full (indexing possible) |
| **Compliance** | Strongest | Depends on implementation |

---

## Re-encryption (Envelope Encryption)

### Definition
Envelope encryption is a technique where data is encrypted multiple times with different keys, allowing for secure key rotation without re-encrypting the entire dataset.

### Why Envelope Encryption?

```
Problem: Data encrypted with Key A
         Need to rotate to Key B
         Dataset too large to re-encrypt

Solution: Encrypt the Data Encryption Key (DEK), not the data itself
```

### Envelope Encryption Workflow

```
Step 1: Initial Encryption
┌─────────────────────────────────────┐
│ Plaintext Data                      │
│ (Sensitive information)             │
│ "Customer records, health data..."  │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│ Generate Data Encryption Key (DEK)  │
│ (Random, unique per object)         │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│ Encrypt plaintext with DEK          │
│ AES-256 encryption                  │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│ Ciphertext (encrypted data)         │
│ "#$@!%^&*()"                        │
└─────────────────────────────────────┘

Step 2: Key Encryption
┌─────────────────────────────────────┐
│ Plaintext DEK (256-bit key)         │
│ "ABC123XYZ789..."                   │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│ Encrypt DEK with Master Key (MEK)   │
│ (Key Management Service - KMS)      │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│ Encrypted DEK                       │
│ "#$@!%^&*()_+[]"                    │
└─────────────────────────────────────┘

Step 3: Storage
┌─────────────────────────────────────┐
│ Stored Package:                     │
│ ├─ Ciphertext (encrypted data)      │
│ ├─ Encrypted DEK                    │
│ └─ Metadata (algorithm, version)    │
└─────────────────────────────────────┘
```

### Decryption Process

```
Step 1: Retrieve Encrypted Package
┌──────────────────────────┐
│ Ciphertext (data)        │
│ Encrypted DEK            │
│ Metadata                 │
└──────────────────────────┘

Step 2: Decrypt DEK with Master Key (KMS)
┌──────────────────────────┐
│ Encrypted DEK            │
└──────────────────────────┘
           ↓
    (Request to KMS)
    (Provide MEK)
           ↓
┌──────────────────────────┐
│ Plaintext DEK            │
└──────────────────────────┘

Step 3: Decrypt Data with DEK
┌──────────────────────────┐
│ Ciphertext + DEK         │
└──────────────────────────┘
           ↓
    AES-256 Decryption
           ↓
┌──────────────────────────┐
│ Plaintext (original data)│
└──────────────────────────┘
```

### Key Rotation with Envelope Encryption

```
Scenario: Need to rotate from MEK-A to MEK-B

Before (with MEK-A):
┌───────────────────────────┐
│ Ciphertext (data)         │
│ Encrypted DEK (with MEK-A)│
└───────────────────────────┘

Step 1: Decrypt with MEK-A
Encrypted DEK (MEK-A) → Decrypt with MEK-A → Plaintext DEK

Step 2: Re-encrypt with MEK-B
Plaintext DEK → Encrypt with MEK-B → Encrypted DEK (MEK-B)

After (with MEK-B):
┌───────────────────────────┐
│ Ciphertext (data) [NO CHANGE]
│ Encrypted DEK (with MEK-B)[UPDATED]
└───────────────────────────┘

Benefit: Data ciphertext remains unchanged! Only DEK re-encrypted
```

### Advantages of Envelope Encryption

```
✅ Efficient Key Rotation
   - Only re-encrypt DEK, not entire dataset
   - Millions of objects rotated quickly

✅ Scalability
   - Supports large-scale key rotation
   - No performance impact on data access

✅ Flexibility
   - Different DEKs for different objects
   - Granular access control per object

✅ Compliance
   - Meets regulatory key rotation requirements
   - Audit trail for key management

✅ Security
   - MEK stays in KMS (never exposed)
   - DEK can be temporarily decrypted for use
```

---

## Encryption in Cloud Providers

### AWS Encryption Services

#### 1. S3 Server-Side Encryption
```
SSE-S3 (Default):
  └─ AWS manages keys
  └─ Simple, no configuration
  
SSE-KMS:
  └─ Customer manages keys in AWS KMS
  └─ Audit trail available
  └─ Granular access control
  
SSE-C:
  └─ Customer provides keys
  └─ AWS stores encrypted data
  └─ Customer keeps keys
```

#### 2. AWS KMS (Key Management Service)
```
Features:
├─ Create and manage encryption keys
├─ Automatic key rotation
├─ Audit logging (CloudTrail)
├─ CloudHSM integration (hardware)
└─ Multi-region key support
```

#### 3. AWS Data Encryption Workflow
```
┌─ Application
│  │
│  ├─ Data to encrypt
│  │
│  └─ Call KMS GenerateDataKey
│     │
│     ├─ KMS returns:
│     │  ├─ Plaintext DEK
│     │  └─ Encrypted DEK
│     │
│     └─ Application:
│        ├─ Encrypt data with plaintext DEK
│        ├─ Store encrypted data + encrypted DEK
│        └─ Discard plaintext DEK
│
│  Later - Decryption:
│  ├─ Retrieve encrypted DEK
│  ├─ Call KMS Decrypt
│  │  └─ KMS returns plaintext DEK
│  ├─ Decrypt data with DEK
│  └─ Discard plaintext DEK
```

### Azure Encryption Services

#### 1. Azure Storage Encryption
```
Azure Storage Service Encryption:
├─ Encryption at Rest: Default
├─ Encryption in Transit: HTTPS enforced
├─ Key Management:
│  ├─ Microsoft-managed keys (default)
│  └─ Customer-managed keys (Azure Key Vault)
```

#### 2. Azure Key Vault
```
Features:
├─ Centralized key management
├─ Encryption keys, secrets, certificates
├─ Soft-delete and purge protection
├─ Automatic backup and recovery
├─ Role-based access control (RBAC)
```

### Google Cloud Encryption

#### 1. Google Cloud Storage Encryption
```
Default Encryption:
├─ Google-managed keys
├─ Automatic encryption/decryption
├─ No customer configuration needed

Customer-managed Keys (CMEK):
├─ Customer creates key in Cloud KMS
├─ Google Cloud uses customer's key
├─ Customer controls key access
```

#### 2. Google Cloud KMS
```
Key Management:
├─ Create and manage keys
├─ Automatic key rotation
├─ Audit logging with Cloud Logging
├─ Multi-region key support
```

---

## Encryption Scenarios & Examples

### Scenario 1: Encrypting User Passwords

```
Database Storage:
❌ WRONG: Store plaintext password
  password = "MyPassword123"

✅ CORRECT: Hash + Optional Encrypt
  hash = SHA-256("MyPassword123") = "abc123..."
  encrypted_hash = AES-256(hash, key) = "#$@!%^&*()"

Process:
1. User enters password
2. Hash password
3. Encrypt hash
4. Store encrypted hash

Verification:
1. User enters password at login
2. Hash new password
3. Encrypt hash
4. Compare with stored encrypted hash
```

### Scenario 2: Encrypting Email Data

```
Sender: alice@example.com
Message: "Confidential business strategy..."

Server-Side Encryption:
1. Alice sends plaintext over HTTPS
2. Email server receives plaintext
3. Server encrypts with SSE-KMS
4. Stores encrypted email

Decryption:
1. Alice logs in
2. Server retrieves encrypted email
3. Server decrypts (Alice has access)
4. Shows plaintext to Alice

Bob's Access:
1. Alice forwards email to Bob
2. Server creates new encrypted copy (Bob's DEK)
3. Bob can decrypt and read

vs. Client-Side Encryption:
1. Alice encrypts locally before sending
2. Server stores ciphertext (can't read)
3. Alice sends key to Bob separately
4. Bob decrypts with key

Security: Client-side is stronger (server can't read)
Convenience: Server-side is easier (server handles everything)
```

### Scenario 3: Database Field Encryption

```
Database Table: Customers

❌ WITHOUT ENCRYPTION:
│ ID │ Name              │ SSN          │ Email             │
├────┼───────────────────┼──────────────┼───────────────────┤
│ 1  │ John Smith        │ 123-45-6789  │ john@example.com  │
│ 2  │ Jane Doe          │ 987-65-4321  │ jane@example.com  │

Risk: Database breach = all data exposed

✅ WITH FIELD-LEVEL ENCRYPTION:
│ ID │ Name              │ SSN (encrypted)      │ Email (encrypted) │
├────┼───────────────────┼──────────────────────┼──────────────────┤
│ 1  │ John Smith        │ #$@!%^&*()_+[]      │ X#@$%^&*()       │
│ 2  │ Jane Doe          │ {}|:<>,.?/\|        │ Z#@$%^&*()       │

Process:
├─ Name: plaintext (not sensitive)
├─ SSN: encrypted (sensitive)
└─ Email: encrypted (sensitive)

Search: Can search by Name, but not by SSN
        (Unless using searchable encryption)
```

---

## Encryption Best Practices

### Design Principles

```
✅ DO:
├─ Use established algorithms (AES-256, RSA-2048+)
├─ Implement envelope encryption
├─ Separate data from keys
├─ Use TLS/HTTPS for data in transit
├─ Implement key rotation (annual minimum)
├─ Log all encryption/decryption operations
├─ Use hardware security modules (HSM) for master keys
├─ Implement least privilege access to keys

❌ DON'T:
├─ Use weak algorithms (DES, MD5)
├─ Hard-code keys in applications
├─ Store keys with data
├─ Use same key for all data
├─ Skip key rotation
├─ Mix encryption concerns with application logic
├─ Trust single key storage location
└─ Ignore compliance requirements
```

### Key Management Best Practices

```
Key Generation:
├─ Use cryptographically secure random generators
├─ Generate keys of adequate length (256+ bits)
├─ Never reuse keys across different purposes

Key Storage:
├─ Store in dedicated KMS (AWS KMS, Azure Key Vault)
├─ Use HSM for master keys
├─ Implement access controls
├─ Enable audit logging

Key Rotation:
├─ Establish rotation schedule (annual)
├─ Rotate compromised keys immediately
├─ Keep old keys for decryption of old data
├─ Automate rotation process

Key Destruction:
├─ Securely destroy decommissioned keys
├─ Use NIST-approved destruction methods
├─ Document destruction for compliance
```

---

## Encryption Workflow Comparison

### Complete Data Lifecycle with Encryption

```
┌─ Data Creation
│  └─ Generate encryption key
│     └─ Encrypt data with key
│        └─ Store key in KMS
│
├─ Data Storage
│  └─ Ciphertext in database/cloud
│     └─ DEK encrypted with MEK
│        └─ MEK in secure KMS
│
├─ Data Access
│  ├─ User requests data
│  ├─ System requests DEK from KMS
│  ├─ KMS verifies access rights
│  ├─ KMS returns decrypted DEK
│  ├─ System decrypts data
│  └─ User receives plaintext
│
├─ Key Rotation
│  ├─ Generate new MEK
│  ├─ Decrypt DEK with old MEK
│  ├─ Re-encrypt DEK with new MEK
│  └─ Deprecate old MEK
│
├─ Data Sharing
│  ├─ User B requests data
│  ├─ System checks authorization
│  ├─ Generate B's own DEK
│  ├─ Re-encrypt data with B's DEK
│  └─ B can decrypt with access to B's key
│
└─ Data Deletion
   ├─ Delete plaintext data
   ├─ Delete DEK
   ├─ DEK deletion triggers key destruction
   └─ Data irrecoverable
```

---

## Hinglish Explanation

### Data Encryption Kya Hai?

**Simple Matlab:**
Aapka data ko secret code mein convert karna taaki koi unauthorized nahi padh sake. Like secret message likha karna!

Aapka sensitive data ko padh na paye aur samajh na paye koi unauthorized person.

### Encryption vs Decryption

```
Encryption:
Plaintext (Readable) → Algorithm + Key → Ciphertext (Unreadable)
Example: "Password123" → AES-256 → "#$@!%^&*()"

Decryption:
Ciphertext (Unreadable) → Algorithm + Key → Plaintext (Readable)
Example: "#$@!%^&*()" → AES-256 → "Password123"
```

### Types of Keys - Samjho

**Symmetric Key (Ek Tarah Ki Key):**
```
Alice aur Bob dono ke paas ek hi key hai.

Alice                                Bob
  │                                  │
  ├─ Plaintext: "Secret"            │
  ├─ Key: "ABC123"                  ├─ Key: "ABC123" (same key)
  ├─ Encrypt                        │
  │                                  │
  └─ Ciphertext ─────────────────→ ├─ Decrypt
                                     └─ Plaintext: "Secret"

Fayde: Tez, simple
Nuqsan: Key share karna padta hai (risky)
```

**Asymmetric Key (Do Tarah Ki Key):**
```
Alice ke paas ek pair hai: Public Key + Private Key
Bob ko public key pata hai

Alice                                Bob
  │                                  │
  ├─ Plaintext: "Secret"            │
  ├─ Bob's Public Key (publicly shared)
  ├─ Encrypt with Bob's public key  │
  │                                  │
  └─ Ciphertext ─────────────────→ ├─ Private Key (secret)
                                     ├─ Decrypt with private key
                                     └─ Plaintext: "Secret"

Fayde: Key share karna secure, scalable
Nuqsan: Slow, complex
```

### Server-Side vs Client-Side Encryption

**Server-Side (Cloud Provider Encrypts):**
```
User                        Cloud Server
  │                              │
  └─ Plaintext data ───────────→ ├─ Receive plaintext
                                 ├─ Encrypt locally
                                 ├─ Store ciphertext
                                 └─ Key stored in KMS
                                 
Fayde:
├─ Easy setup
├─ Cloud provider manages keys
├─ Can search encrypted data
├─ Good for backups

Nuqsan:
├─ Cloud provider has access
├─ Less privacy
└─ Regulatory issues possible
```

**Client-Side (User Encrypts):**
```
User                        Cloud Server
  │                              │
  ├─ Plaintext data
  ├─ Encrypt locally (user's key)
  │
  └─ Ciphertext ────────────────→ ├─ Receive ciphertext
                                  ├─ Store ciphertext
                                  └─ Cannot decrypt (no key)
                                  
Fayde:
├─ Maximum security
├─ Cloud provider cannot access
├─ Best for sensitive data
├─ Privacy guaranteed

Nuqsan:
├─ User manages keys
├─ Difficult recovery
├─ Cannot search content
└─ More complex
```

### Envelope Encryption - Aasan Samjho

**Problem:**
```
Data bada hai, 1 Million files.
Key change karna padta hai (rotation).

Simple approach: Har file ko decrypt karo, naya key se encrypt karo.
Time: Bahut jayada (weeks lag sakte hain)
Cost: Bahut jayada
Risk: Process mein error possible
```

**Solution - Envelope Encryption:**
```
Step 1: 
File → Encrypt with DEK → Ciphertext (stored)

Step 2:
DEK → Encrypt with MEK → Encrypted DEK (stored with file)

Key Rotation:
Old MEK se DEK nikalo → Naya MEK se encrypt karo

Ciphertext: SAME (no change)
Only Encrypted DEK: CHANGE

Time: Kuch minutes
Cost: Very low
Risk: No data re-encryption needed

Fayde: File mein aayi huyi ciphertext nahi badli, sirf DEK badli!
```

### Real-Life Example

```
Bank Account Example:

Traditional (Risky):
Account Balance: 50000 → Store plaintext
                        Risk: Database hack = Money stolen

Server-Side Encryption:
Account Balance: 50000 → Encrypt with SSE-KMS → #$@!%^&*()
                        Decrypt only when user logs in
                        Bank has keys
                        
Client-Side Encryption (Maximum Safe):
User ke Computer:       Cloud Server:
Balance: 50000       →  (Encrypted)
Encrypt locally         Store ciphertext
               ↓        Cannot see balance
            Key with user (bank can't access)
```

### Workflow Samjho

**Simple Data Encryption Workflow:**
```
1. User creates data:
   "Secret document"
   
2. Choose encryption:
   - Server-side OR Client-side?
   - Symmetric OR Asymmetric?
   
3. Encryption process:
   Data + Key → Algorithm → Ciphertext
   
4. Storage:
   Ciphertext store (database/cloud)
   Key store (KMS)
   
5. Access later:
   Request data → System decrypts → User gets plaintext
   
6. Key rotation:
   Old key → New key (automatic)
   
7. Delete:
   Data delete → Key delete → Permanent
```

---

## Conclusion

Data encryption is essential for:
- **Confidentiality**: Protecting data from unauthorized access
- **Compliance**: Meeting regulatory requirements (GDPR, HIPAA, PCI-DSS)
- **Security**: Protecting against breaches and theft
- **Trust**: Ensuring users' data is safe
- **Integrity**: With authentication, ensures data hasn't been modified

Proper encryption implementation requires choosing the right approach (server-side vs client-side), using strong keys (symmetric vs asymmetric), implementing envelope encryption for scalability, and maintaining rigorous key management practices.
