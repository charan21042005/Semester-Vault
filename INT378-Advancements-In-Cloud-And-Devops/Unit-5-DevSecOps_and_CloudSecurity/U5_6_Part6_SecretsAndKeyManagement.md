# 🗝️ UNIT V — PART 6: SECRETS AND KEY MANAGEMENT

> **Covered in this document:** what secrets are and why they leak ("secret sprawl") → the **secrets lifecycle** → golden rules → **cryptography basics** you must know (symmetric vs asymmetric, hashing vs encryption, HMAC, signatures, TLS, password hashing) → **key management concepts** (key hierarchy, envelope encryption, rotation, HSMs) → **AWS KMS** in depth (key types, policies, aliases, CLI, envelope encryption with a **tested Python demo**) → **AWS Secrets Manager vs SSM Parameter Store** (create, retrieve, rotate, resource policies; **tested Python demo**) → **HashiCorp Vault** (architecture, seal/unseal, auth methods, policies, KV, **dynamic secrets**, transit engine, leases; BUSL licence and OpenBao) → **Azure Key Vault and GCP equivalents** → **secrets in CI/CD** (Jenkins credentials, GitHub OIDC trust policy, GitLab) → **secrets in Kubernetes** (External Secrets Operator, CSI driver, Sealed Secrets, SOPS) → **secrets in Docker/serverless/IaC** → **certificate and TLS management** (PKI, ACM, Let's Encrypt, cert-manager, shorter certificate lifetimes, mTLS) → **detecting leaks** (gitleaks, push protection) → **incident response for a leaked secret** → **secretless architectures and workload identity** → a comparison table of secret stores → checklist → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 Almost every breach story in Part 1 (Codecov, Uber, CircleCI, tj-actions, Trivy) ends with **stolen secrets**. Part 6 is your syllabus item: **"secrets and key management."** (The Practical 7 requirement "securely managing application secrets" uses this.)

---

# 1️⃣ WHAT ARE SECRETS? 🔑

> A **secret** is any value that grants access or proves identity, and must be kept confidential.

| Type | Examples |
|---|---|
| **Credentials** | Passwords, database logins, SSH private keys |
| **API keys and tokens** | Cloud access keys, GitHub tokens, Stripe/Slack keys, JWT signing keys, OAuth client secrets |
| **Cryptographic keys** | TLS private keys, encryption keys (KMS data keys), code-signing keys |
| **Certificates (private part)** | Client/server cert keys |
| **Sensitive config** | Connection strings with passwords, webhook secrets |

## 1.1 Secret sprawl: how secrets leak ⚠️

```
Hard-coded in source ✓  committed to Git history ✓  in Dockerfile ENV/ARG ✓  baked into image layers ✓  printed in CI logs ✓
.env files shared in chat/email ✓  in wikis/tickets ✓  in Terraform state/tfvars ✓  in browser JS bundles ✓  on developer laptops ✓  in backups/crash dumps ✓
```

Public scanners (and attackers) scan GitHub continuously: a leaked cloud key can be abused **within minutes**.

## 1.2 The secrets lifecycle ⭐

```
GENERATE (strong, random) → STORE (encrypted vault/manager) → DISTRIBUTE (just-in-time, least privilege) → USE (in memory, never logged)
        → ROTATE (regularly + on suspicion) → REVOKE (offboarding/compromise) → DESTROY (retire safely)
        + AUDIT every access
```

## 1.3 Golden rules ✅

```
1. NEVER store secrets in code, images, logs, tickets, chat or Git.        5. Prefer SHORT-LIVED / dynamic credentials over long-lived ones.
2. Store them in a purpose-built secrets manager (encrypted, access-controlled, audited).  6. Rotate regularly and automatically; rotate immediately on exposure.
3. Give each app/job its OWN secret with least privilege (no shared admin creds).          7. Prefer IDENTITY (roles, OIDC, workload identity) over secrets: "secretless".
4. Fetch at RUNTIME with the workload's identity; keep out of environment dumps/logs.       8. Scan for leaks continuously; have a leak-response runbook.
```

---

# 2️⃣ CRYPTOGRAPHY BASICS FOR DEVSECOPS ⭐⭐⭐

## 2.1 Four building blocks

| Primitive | Purpose | Examples | Notes |
|---|---|---|---|
| **Symmetric encryption** | Encrypt/decrypt with the **same key**; fast, for bulk data | **AES-256-GCM** (authenticated), ChaCha20-Poly1305 | Key distribution is the hard part |
| **Asymmetric encryption** | **Public/private key pair**: encrypt with public, decrypt with private; or sign with private, verify with public | **RSA (≥2048, prefer 3072+)**, **ECC (P-256, Ed25519)** | Slower; used for key exchange, signatures, certificates |
| **Hashing** | One-way fingerprint; same input → same output; can't reverse | **SHA-256/SHA-3** | **MD5 and SHA-1 are broken** for security use |
| **MAC/HMAC** | Hash with a secret key: integrity + authenticity | **HMAC-SHA256** (webhooks, JWT HS256) | Both sides share the key |
| **Digital signature** | Prove origin and integrity with a private key | RSA-PSS, ECDSA, **Ed25519** (cosign, code signing, JWT RS256/ES256) | Verifiers need only the public key |

## 2.2 Encryption ≠ Hashing ≠ Encoding ⭐ (classic viva)

| | Encryption | Hashing | Encoding |
|---|---|---|---|
| Reversible? | Yes (with key) | **No** | Yes (no key) |
| Purpose | Confidentiality | Integrity/fingerprint/password verification | Data format (Base64, URL-encoding) |
| Security? | Yes | Yes (for integrity) | **None** (Kubernetes Secret base64 is encoding!) |
| Example | AES-GCM | SHA-256, bcrypt | Base64 |

## 2.3 Password storage ⭐

```
✘ Plaintext, MD5, SHA-1, or unsalted SHA-256 (fast hashes are cracked at billions per second)
✔ Use a slow, salted, adaptive password hash: Argon2id (preferred), bcrypt, scrypt, PBKDF2 (with high iterations)
✔ Unique random SALT per password (stops rainbow tables) ; optional PEPPER (secret stored outside the DB)
✔ Python: werkzeug.security.generate_password_hash / check_password_hash (used in the secure demo), or argon2-cffi / bcrypt libraries
```

## 2.4 TLS in one picture 🔒

```
Client ──ClientHello (versions, ciphers)──▶ Server
       ◀──ServerHello + CERTIFICATE (public key, signed by a CA)──
Client verifies the certificate chain (trusted CA, hostname, not expired)
Both derive a shared SESSION KEY (ephemeral key exchange: ECDHE → forward secrecy)
Data is then encrypted with a fast symmetric cipher (AES-GCM/ChaCha20) with integrity
```

Use **TLS 1.2+ (prefer 1.3)**, strong cipher suites, HSTS, valid certificates; **mTLS** = both sides present certificates (service-to-service identity).

## 2.5 Quantum note (details in Part 7)

Large quantum computers could break RSA/ECC key exchange and signatures; **NIST standardized post-quantum algorithms in 2024** (ML-KEM, ML-DSA, SLH-DSA). Plan **crypto-agility** (ability to swap algorithms) and inventory where cryptography is used.

---

# 3️⃣ KEY MANAGEMENT CONCEPTS ⭐⭐

> **Key management** = securely generating, storing, using, rotating, backing up and destroying **cryptographic keys**. Rule: **never hard-code keys; never keep encryption keys next to the data they protect; control and audit key use.**

## 3.1 Key hierarchy and ENVELOPE ENCRYPTION ⭐⭐⭐

Encrypting large data directly with a central key is slow and exposes the key. **Envelope encryption** uses two levels:

```
KEK / MASTER KEY (in KMS/HSM; never leaves; used only to wrap/unwrap small keys)
        │ encrypts/decrypts
        ▼
DEK  = Data Encryption Key (random AES-256 key generated per object/file/record)
        │ encrypts the actual DATA locally (fast)
        ▼
STORE:  [ encrypted data ] + [ DEK encrypted by the master key ]   (plaintext DEK is discarded from memory)

DECRYPT: send encrypted DEK to KMS → KMS (after IAM + key-policy check) returns DEK → decrypt the data locally
```

Benefits: the master key **never leaves** KMS/HSM; **fast** local bulk encryption; **per-object keys** limit blast radius; **centralized access control and audit** on every unwrap; **rotating the master key** doesn't require re-encrypting all data (re-wrap DEKs). S3 SSE-KMS, EBS, RDS and Secrets Manager all use envelope encryption internally.

## 3.2 Other key concepts

| Concept | Meaning |
|---|---|
| **Key rotation** | Replace keys periodically/after exposure (new key version; old versions kept to decrypt old data) |
| **Key separation** | Different keys per environment/application/data class; separate signing vs encryption keys |
| **HSM** (Hardware Security Module) | Tamper-resistant hardware that generates/stores keys and performs crypto; **FIPS 140-2/140-3** validated; cloud HSMs: AWS CloudHSM, Azure Managed HSM |
| **BYOK/HYOK** | Bring/hold your own key for sovereignty needs |
| **Key escrow/backup** | Controlled recovery (careful: more copies = more risk) |
| **Key destruction** | Delete keys = crypto-shredding data (irreversible; use waiting periods) |
| **Split knowledge / dual control** | No single person can use/export a master key |
| **Access policy + audit** | Who can encrypt/decrypt/administer, logged (CloudTrail) |

---

# 4️⃣ AWS KMS (KEY MANAGEMENT SERVICE) ⭐⭐⭐

## 4.1 Key types

| Type | Owner | Notes |
|---|---|---|
| **AWS owned keys** | AWS | Invisible to you; default for some services |
| **AWS managed keys** (`aws/s3`, `aws/ebs`) | AWS creates in your account | Rotated automatically; limited control |
| **Customer managed keys (CMKs/KMS keys)** | **You** | Full control over policy, rotation, deletion, grants; **recommended for sensitive data** |
| **Symmetric (AES-256-GCM)** | Most common | Encrypt/decrypt/generate data keys; key material never leaves KMS |
| **Asymmetric (RSA/ECC)** | Signing/verification or encryption | Public key can be downloaded |
| **HMAC keys** | Generate/verify MACs | |
| **Multi-Region keys** | Same key ID/material replicated | DR/global apps |
| **Imported key material / XKS / CloudHSM-backed** | Special compliance needs | |

## 4.2 Access control: key policy + IAM + grants ⭐

```
Every KMS key has a KEY POLICY (resource policy). Access requires the key policy to allow it (directly or by delegating to IAM) AND the caller's IAM policy.
Separate duties: KEY ADMINISTRATORS (manage the key: no decrypt) vs KEY USERS (encrypt/decrypt) vs AWS services (via grants/conditions).
```

Example key policy statements (conceptual):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "EnableIAMUserPermissions", "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::ACCOUNT_ID:root" }, "Action": "kms:*", "Resource": "*" },
    { "Sid": "AllowAppRoleToUseKey", "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::ACCOUNT_ID:role/web-app-role" },
      "Action": ["kms:Decrypt", "kms:GenerateDataKey"], "Resource": "*",
      "Condition": { "StringEquals": { "kms:EncryptionContext:app": "billing" } } }
  ]
}
```

**Encryption context** = non-secret key/value pairs bound to the ciphertext (authenticated data): decrypt fails if it doesn't match, and it appears in CloudTrail logs (great for auditing and least privilege).

## 4.3 CLI essentials

```bash
aws kms create-key --description "app data key" --key-usage ENCRYPT_DECRYPT --origin AWS_KMS
aws kms create-alias --alias-name alias/app-data --target-key-id <key-id>
aws kms enable-key-rotation --key-id <key-id>                       # automatic rotation of key material (default yearly; rotation period configurable)
aws kms encrypt --key-id alias/app-data --plaintext fileb://note.txt --query CiphertextBlob --output text | base64 -d > note.enc     # only for small data (≤ 4 KB)
aws kms decrypt --ciphertext-blob fileb://note.enc --query Plaintext --output text | base64 -d
aws kms generate-data-key --key-id alias/app-data --key-spec AES_256       # returns Plaintext DEK + CiphertextBlob (envelope encryption)
aws kms schedule-key-deletion --key-id <key-id> --pending-window-in-days 7  # deletion has a 7-30 day waiting period (disable first!)
aws kms list-grants --key-id <key-id> ; aws kms describe-key --key-id alias/app-data
```

## 4.4 ENVELOPE ENCRYPTION IN PYTHON (TESTED with moto) 🧪

`secrets_kms_demo.py` (from the lab bundle):

```python
def encrypt(plaintext: bytes, kms_key_id: str) -> dict:
    kms = boto3.client("kms", region_name=REGION)
    data_key = kms.generate_data_key(KeyId=kms_key_id, KeySpec="AES_256")   # plaintext key + same key encrypted under the KMS key
    nonce = os.urandom(12)
    ciphertext = AESGCM(data_key["Plaintext"]).encrypt(nonce, plaintext, None)
    # store ONLY: encrypted data key + nonce + ciphertext (discard the plaintext data key now)
    return {"encrypted_key": data_key["CiphertextBlob"], "nonce": nonce, "ciphertext": ciphertext}

def decrypt(blob: dict) -> bytes:
    kms = boto3.client("kms", region_name=REGION)
    key = kms.decrypt(CiphertextBlob=blob["encrypted_key"])["Plaintext"]     # KMS checks IAM + key policy
    return AESGCM(key).decrypt(blob["nonce"], blob["ciphertext"], None)
```

Run result (tested locally with the `moto` AWS mock; no AWS account needed):

```
secret read back: S3cr3t-From-Manager
stored ciphertext (first 16 bytes): d1b70bc75c35e0a30586051200b6033f
decrypted: top secret customer data
```

On real AWS: remove the `moto` block, give the role `kms:GenerateDataKey` and `kms:Decrypt` on the key, and `secretsmanager:GetSecretValue` on the secret. (The AWS Encryption SDK and the S3 Encryption Client implement this pattern for you.)

---

# 5️⃣ AWS SECRETS MANAGER vs SSM PARAMETER STORE ⭐⭐⭐

| | **Secrets Manager** | **SSM Parameter Store** |
|---|---|---|
| Purpose | Store, **rotate**, and audit secrets | Store configuration and (SecureString) secrets |
| Encryption | Always KMS-encrypted | `SecureString` uses KMS; `String` is plaintext |
| **Automatic rotation** | **Yes** (Lambda rotation functions; built-in for RDS/Aurora/Redshift/DocumentDB) | No built-in rotation |
| Versioning | Staging labels (`AWSCURRENT`, `AWSPREVIOUS`) | Version numbers |
| Cross-account sharing | Resource policies | Limited (advanced parameters) |
| Cost | Per secret per month + API calls | Standard parameters free; advanced have a small fee |
| Best for | Database credentials, API keys needing rotation | App config, feature flags, non-rotating secrets, cheap storage |

## 5.1 CLI

```bash
aws secretsmanager create-secret --name prod/app/db --secret-string '{"username":"admin","password":"S3cr3t!"}'
aws secretsmanager get-secret-value --secret-id prod/app/db --query SecretString --output text
aws secretsmanager put-secret-value --secret-id prod/app/db --secret-string '{"username":"admin","password":"NewS3cr3t!"}'
aws secretsmanager rotate-secret --secret-id prod/app/db --rotation-lambda-arn <arn> --rotation-rules AutomaticallyAfterDays=30
aws ssm put-parameter --name /prod/app/api-url --value "https://api.example.com" --type String
aws ssm put-parameter --name /prod/app/api-token --value "tok_abc" --type SecureString --key-id alias/app-data
aws ssm get-parameter --name /prod/app/api-token --with-decryption
```

(Avoid typing real secrets on the command line: shell history and process lists can expose them; use `--secret-string file://secret.json` or a pipe, and clear history.)

## 5.2 Read a secret in the application (boto3; tested with moto)

```python
def get_db_password(secret_id: str) -> str:
    client = boto3.client("secretsmanager", region_name=REGION)
    value = client.get_secret_value(SecretId=secret_id)
    return json.loads(value["SecretString"])["password"]
```

Best practices: the app's **IAM role** (instance/task/pod role) is allowed `secretsmanager:GetSecretValue` on **only that secret ARN**; **cache** the secret in memory (AWS caching client) to cut cost/latency; **re-read on rotation**; never log it.

## 5.3 Rotation patterns ⭐

```
SINGLE-USER rotation:    update the password of ONE DB user in place (brief window where old credentials fail)
ALTERNATING-USERS:       two DB users (A/B); rotate the inactive one, switch AWSCURRENT → zero-downtime
RDS "managed master password": RDS/Aurora creates and rotates the master password in Secrets Manager for you (manage_master_user_password = true in Terraform; see the secure_tf demo)
Rotation steps (Lambda): createSecret → setSecret (change in the DB) → testSecret → finishSecret (move AWSCURRENT label)
```

---

# 6️⃣ HASHICORP VAULT ⭐⭐⭐

> **Vault** is a secrets-management and data-protection platform that provides **secure secret storage, dynamic (on-demand) secrets, encryption-as-a-service, identity-based access and full audit logging**, cloud-agnostic.

Licensing note (exam-relevant): HashiCorp moved Vault (like Terraform, Unit II) to the **Business Source License (BSL)** in 2023; the community fork is **OpenBao** (Linux Foundation, MPL-2.0). HashiCorp is now part of IBM. Check the current licence terms when choosing.

## 6.1 Architecture and key concepts

```
 Client/app ──authenticates──▶ VAULT SERVER ──▶ policy check ──▶ SECRETS ENGINE (KV, database, AWS, PKI, transit) ──▶ returns secret + LEASE
                                   │ audit device logs every request ; storage backend (Integrated Raft/Consul) holds ENCRYPTED data
                                   └─ SEALED at rest: needs unsealing to access the master key
```

| Concept | Meaning |
|---|---|
| **Seal / Unseal** | Vault starts **sealed** (data encrypted; master key not in memory). Unseal with **Shamir's Secret Sharing** (e.g., 5 key shares, any 3 unseal) or **auto-unseal** via a cloud KMS/HSM |
| **Auth methods** | How clients prove identity: **AppRole**, **Kubernetes**, **AWS IAM/EC2**, **OIDC/JWT (GitHub Actions)**, LDAP, GitHub, userpass, TLS certs |
| **Tokens** | Vault's session credential with a TTL and attached **policies** |
| **Policies (HCL)** | Path-based allow rules (`read`, `create`, `update`, `delete`, `list`) |
| **Secrets engines** | Pluggable backends: **KV v1/v2** (static), **Database** (dynamic DB users), **AWS** (dynamic IAM creds), **PKI** (certificates), **Transit** (encrypt/sign as a service), SSH, TOTP |
| **Leases/TTL** | Every dynamic secret has a lease and is **revoked/expired automatically** |
| **Audit devices** | Tamper-evident logs of every request/response (HMAC'd values) |
| **Namespaces** (Enterprise/HCP) | Multi-tenancy |
| **Response wrapping** | One-time wrapped tokens to deliver a secret safely ("cubbyhole") |

## 6.2 Hands-on commands (dev server, for learning only; NOT tested here)

```bash
vault server -dev                                    # in-memory dev server (auto-unsealed, root token printed): NEVER for production
export VAULT_ADDR='http://127.0.0.1:8200' ; export VAULT_TOKEN='<root token from output>'

vault kv put secret/myapp db_password='S3cr3t!' api_key='abc123'      # KV v2 secret
vault kv get secret/myapp ; vault kv get -field=db_password secret/myapp
vault kv metadata get secret/myapp                                      # versions

# policy: read-only to one path
cat > myapp-read.hcl <<'EOF'
path "secret/data/myapp" { capabilities = ["read"] }
EOF
vault policy write myapp-read myapp-read.hcl

# AppRole auth for an application
vault auth enable approle
vault write auth/approle/role/myapp token_policies="myapp-read" token_ttl=1h token_max_ttl=4h secret_id_ttl=10m
vault read auth/approle/role/myapp/role-id
vault write -f auth/approle/role/myapp/secret-id
vault write auth/approle/login role_id=<role-id> secret_id=<secret-id>     # returns a short-lived client token
```

## 6.3 Dynamic secrets ⭐⭐⭐ (Vault's superpower)

Instead of a shared, long-lived DB password, Vault **creates a unique temporary DB user per request** and deletes it when the lease expires.

```bash
vault secrets enable database
vault write database/config/mysql plugin_name=mysql-database-plugin connection_url="{{username}}:{{password}}@tcp(db:3306)/" \
      allowed_roles="app" username="vault-admin" password="<admin pw>"
vault write database/roles/app db_name=mysql creation_statements="CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}'; GRANT SELECT ON app.* TO '{{name}}'@'%';" \
      default_ttl=1h max_ttl=24h
vault read database/creds/app          # → username: v-approle-app-xyz   password: A1b2... (valid 1 hour, then auto-revoked)
```

Benefits: **no shared credentials, automatic expiry and revocation, per-service audit, tiny blast radius if leaked.**

## 6.4 Transit engine: "encryption as a service"

```bash
vault secrets enable transit
vault write -f transit/keys/orders
vault write transit/encrypt/orders plaintext=$(echo -n "card-1234" | base64)      # returns ciphertext "vault:v1:..."
vault write transit/decrypt/orders ciphertext="vault:v1:..."
vault write -f transit/keys/orders/rotate                                           # rotate key version
```

Apps never see the key; Vault does the crypto (good for apps that can't implement crypto correctly).

## 6.5 Vault in CI/CD and Kubernetes

```
Jenkins:        HashiCorp Vault plugin (AppRole credentials) → secrets injected into the build as masked env vars
GitHub Actions: hashicorp/vault-action using GitHub OIDC/JWT auth (no stored Vault secret)
Kubernetes:     Vault Agent Injector (sidecar writes secrets to files) / Vault CSI provider / Vault Secrets Operator / External Secrets Operator
                auth/kubernetes role bound to a ServiceAccount + namespace
```

Operating Vault in production: HA with **Integrated Storage (Raft)** across AZs, **auto-unseal** with KMS, TLS everywhere, audit devices on, **root token revoked after setup**, backups/snapshots, least-privilege policies, and monitoring (Unit IV: Vault exposes Prometheus metrics).

---

# 7️⃣ AZURE KEY VAULT AND GCP EQUIVALENTS ☁️

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Secrets | Secrets Manager / SSM SecureString | **Key Vault Secrets** | Secret Manager |
| Keys (encryption/signing) | KMS | **Key Vault Keys** (software or HSM-backed), **Managed HSM** | Cloud KMS (+ Cloud HSM) |
| Certificates | ACM / ACM PCA | **Key Vault Certificates** | Certificate Manager / CA Service |
| Access control | IAM + key policies | **Azure RBAC** (preferred) or access policies; Managed Identities | IAM + service accounts |
| Rotation | Secrets Manager rotation, KMS auto-rotate | Rotation policies, Event Grid notifications | Rotation schedules |
| Workload identity | IAM roles / IRSA | **Managed Identity** | Workload Identity |

Azure CLI examples: `az keyvault create --name myvault --resource-group rg --enable-rbac-authorization true`, `az keyvault secret set --vault-name myvault --name db-password --value '...'`, `az keyvault secret show --vault-name myvault --name db-password`. Enable **soft delete** and **purge protection**.

---

# 8️⃣ SECRETS IN CI/CD ⭐⭐⭐ (PRACTICAL 7 LINK)

## 8.1 Jenkins credentials (recap from Unit III, hardened)

```groovy
// username+password
withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'     // single quotes: Jenkins masks the value, the shell reads the env var
}
// secret text passed to a container BY NAME (value never appears in the command line)
withCredentials([string(credentialsId: 'demo-db-password', variable: 'DB_PASSWORD')]) {
    sh 'docker run -d -e DB_PASSWORD myapp:${TAG}'
}
// ✘ NEVER:  echo $DB_PASSWORD   |   sh "curl -H 'Auth: ${TOKEN}' ..."   (Groovy interpolation puts the secret in the command text)
```

Rules: folder-scoped credentials; no secrets in `environment { }` plain text; restrict who can edit pipelines (a malicious Jenkinsfile can print credentials: PPE from Part 2); use the **Credentials Binding** plugin; prefer pulling short-lived secrets from Vault/Secrets Manager.

## 8.2 GitHub Actions: OIDC instead of stored cloud keys ⭐⭐⭐

AWS trust policy for the deploy role (conceptual, validate the exact claims you need):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
      "StringLike":   { "token.actions.githubusercontent.com:sub": "repo:myorg/myrepo:ref:refs/heads/main" }
    }
  }]
}
```

Workflow side: `permissions: id-token: write` + `aws-actions/configure-aws-credentials` with `role-to-assume` (SHA-pinned action). Result: **no AWS keys stored in GitHub**; credentials last minutes; the `sub` condition limits which repo/branch/environment can assume the role.

## 8.3 GitLab CI and others

GitLab: **masked** and **protected** variables, `id_tokens` for OIDC, HashiCorp Vault integration. Cloud build services (CodeBuild, Azure Pipelines): use their **service roles/managed identities** and Key Vault/Secrets Manager integrations.

## 8.4 Secrets in IaC (Unit II link) ⚠️

```
✘ plain passwords in .tf / tfvars / CloudFormation parameters  ✘ secrets in Terraform STATE (it stores resource attributes, incl. generated passwords)
✔ reference managers: data "aws_secretsmanager_secret_version" ... (value still lands in state → protect state: encrypted remote backend, restricted access)
✔ better: let the service generate and hold the secret (RDS manage_master_user_password = true) ; use sensitive = true for outputs ; newer Terraform ephemeral values/write-only arguments where supported
✔ CloudFormation: dynamic references {{resolve:secretsmanager:prod/db:SecretString:password}} ; NoEcho parameters
✔ scan IaC with Checkov (flags hard-coded passwords: tested on the demo RDS password)
```

---

# 9️⃣ SECRETS IN KUBERNETES ⭐⭐ (BUILDS ON PART 5)

| Approach | How it works | Pros/Cons |
|---|---|---|
| **Native Secrets + etcd encryption + RBAC** | Kubernetes `Secret` objects | Simple; secrets live in the cluster/etcd; need good encryption and RBAC |
| **External Secrets Operator (ESO)** | Syncs from AWS Secrets Manager/Vault/Key Vault/GCP SM into K8s Secrets on a schedule | Source of truth outside the cluster; rotation propagates; still creates K8s Secrets |
| **Secrets Store CSI Driver** | Mounts external secrets directly as **files** in the pod (optional sync to Secret) | Fewer copies in etcd; per-pod access |
| **Vault Agent/Injector/Secrets Operator** | Sidecar or operator fetches/renews Vault secrets (incl. dynamic) | Best for dynamic secrets |
| **Sealed Secrets (Bitnami)** | Encrypt a Secret with the cluster's public key → safe to commit to Git; controller decrypts | GitOps-friendly; key management matters |
| **SOPS (+ age/KMS)** | Encrypt values inside YAML files in Git | Works with Flux/Argo CD plugins |

External Secrets Operator example (conceptual YAML):

```yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata: { name: aws-sm, namespace: secure-apps }
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-south-1
      auth:
        jwt:
          serviceAccountRef: { name: flask-sa }       # uses IRSA: the pod identity, no static keys
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata: { name: flask-secrets, namespace: secure-apps }
spec:
  refreshInterval: 1h
  secretStoreRef: { name: aws-sm, kind: SecretStore }
  target: { name: flask-secrets }
  data:
    - secretKey: DB_PASSWORD
      remoteRef: { key: prod/app/db, property: password }
```

(API versions and field names change between ESO releases; check the current docs.)

---

# 🔟 SECRETS IN DOCKER, SERVERLESS AND APPS 🐳

```
DOCKER BUILD: BuildKit  RUN --mount=type=secret,id=...  (not ARG/ENV) ; multi-stage so secrets never reach the final image
DOCKER RUN:   -e NAME (by name) or --env-file with 600 permissions or Docker/Swarm secrets (/run/secrets/NAME) ; avoid `docker run -e PASSWORD=...` in shell history
LAMBDA/ECS:   fetch from Secrets Manager/SSM at cold start (cache it) using the execution role ; use Lambda environment variables only for non-secret config (or encrypt with KMS);
              ECS task definition `secrets:` block references Secrets Manager/SSM ARNs (injected at start)
APPS:         read from env/file/manager ; fail fast if missing ; never log secrets/tokens/PII ; redact in error pages ; short-lived tokens (JWT expiry, refresh rotation)
FRONTEND:     anything shipped to the browser is PUBLIC: never put secret API keys in JS/mobile apps ; call your backend which holds the key
```

---

# 1️⃣1️⃣ CERTIFICATES AND TLS MANAGEMENT ⭐⭐

## 11.1 PKI basics

```
ROOT CA (offline, trusted by browsers/OS) ──signs──▶ INTERMEDIATE CA ──signs──▶ LEAF (server/client) CERTIFICATE (public key + identity + validity + signature)
Browser trusts the leaf if the chain leads to a trusted root, the name matches, and the certificate is valid and not revoked.
```

| Term | Meaning |
|---|---|
| **CSR** | Certificate Signing Request (public key + identity) sent to a CA |
| **SAN** | Subject Alternative Names: the hostnames covered |
| **Revocation** | CRL/OCSP (and short lifetimes) |
| **Private CA** | Internal CA for mTLS/service identity (AWS Private CA, Vault PKI, step-ca, cert-manager) |

## 11.2 Tools

| Tool | Use |
|---|---|
| **AWS Certificate Manager (ACM)** | Free public certs for ALB/CloudFront/API Gateway with **automatic renewal** (private keys never leave AWS) |
| **Let's Encrypt (ACME)** | Free public certificates; clients: certbot, acme.sh, Caddy; HTTP-01/DNS-01 challenges |
| **cert-manager (Kubernetes)** | Automates issuance/renewal of certificates (Let's Encrypt, Vault PKI, private CAs) via `Certificate`/`Issuer` CRDs |
| **Vault PKI / AWS Private CA / step-ca** | Internal PKI with short-lived certs |
| **Service mesh (Istio, Linkerd)** | Automatic mTLS with workload identity (SPIFFE) |

## 11.3 Certificate lifetimes are shrinking ⏳

Public certificate lifetimes are being **reduced in phases** by the CA/Browser Forum (maximum validity dropping from 398 days to about 200 days in 2026, then toward 100 and ultimately 47 days later in the decade; check the current schedule). **Lesson: automate renewal (ACME, ACM, cert-manager); manual certificate renewals will fail.** Monitor expiry (Blackbox exporter `probe_ssl_earliest_cert_expiry`, Unit IV) and alert 30 and 7 days before.

Quick certificate checks:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
curl -vI https://example.com 2>&1 | grep -E "subject|issuer|expire|SSL connection"
```

---

# 1️⃣2️⃣ DETECTING LEAKS 🔎

| Layer | Control |
|---|---|
| **Developer machine** | Pre-commit gitleaks/detect-secrets (Part 2) |
| **Git hosting** | GitHub **secret scanning + push protection**, GitLab secret detection |
| **CI** | gitleaks/TruffleHog on every PR and full-history scans |
| **Images/artifacts** | Trivy secret scanner on images, Syft/Grype artifacts |
| **Cloud** | GuardDuty (credential exfiltration), Access Analyzer, CloudTrail alerts for unusual key use, AWS "compromised key" notices |
| **Public exposure** | Monitor for your keys on public repos/paste sites (vendor tools, `trufflehog github --org`) |
| **Verification** | Tools can test whether a found credential is still **active** (TruffleHog verification), to prioritize |

---

# 1️⃣3️⃣ INCIDENT RESPONSE: A SECRET LEAKED 🚨⭐⭐⭐

```
1. REVOKE/ROTATE IMMEDIATELY  (disable the key/token/password; issue a new one) — assume it is already compromised
2. IDENTIFY EXPOSURE          where (repo, commit, log, image, chat), since when, who could access, was the repo/image public?
3. INVESTIGATE USE            CloudTrail/auth logs for the credential: unfamiliar IPs, regions, API calls, new users/roles/keys, crypto-mining instances, data access
4. CONTAIN                    attach a deny-all policy/session revocation, rotate dependent secrets, rebuild affected images, revoke tokens/sessions
5. ERADICATE                  remove persistence (rogue IAM users/keys, Lambda/cron backdoors), purge the secret from history if needed (git filter-repo/BFG; force-push; invalidate caches/forks)
6. RECOVER                    redeploy with new secrets via the manager; verify monitoring
7. LEARN                      blameless postmortem: how did it get there? add scanning/push protection, move to short-lived creds, update runbooks
```

Remember: **removing the secret from the latest commit is not remediation**: it stays in history and clones.

---

# 1️⃣4️⃣ SECRETLESS ARCHITECTURE AND WORKLOAD IDENTITY ⭐

The best secret is the one you **don't have**:

| Instead of... | Use... |
|---|---|
| Access keys on an EC2 server | **Instance role** (IMDSv2) |
| Keys inside containers | **IRSA/EKS Pod Identity**, AKS/GKE Workload Identity |
| Cloud keys in CI | **OIDC federation** (GitHub/GitLab → cloud role) |
| Shared DB admin password | **IAM database authentication**, Vault dynamic credentials, managed master password |
| Long-lived API tokens between services | **mTLS/SPIFFE identities**, short-lived JWTs |
| Manual certificates | **ACME/ACM/cert-manager** automation |
| Passwords for humans | **SSO + passkeys/FIDO2** |

Remaining challenge: the **"secret zero" problem** (how does a workload prove who it is to get its first secret?). Answer: rely on **platform identity** (cloud instance identity documents, Kubernetes service-account tokens, OIDC tokens issued by the CI platform) rather than a bootstrap password.

---

# 1️⃣5️⃣ COMPARISON OF SECRET STORES ⭐⭐⭐

| | **AWS Secrets Manager** | **SSM Parameter Store** | **HashiCorp Vault / OpenBao** | **Azure Key Vault** | **K8s Secrets (native)** | **Jenkins/GitHub secrets** |
|---|---|---|---|---|---|---|
| Best for | Rotating app/DB secrets on AWS | Config + cheap secrets on AWS | Multi-cloud, dynamic secrets, PKI, encryption service | Azure workloads | Simple in-cluster config | CI/CD variables |
| Encryption | KMS | KMS (SecureString) | Built-in (sealed storage) | HSM/software keys | Base64 (encrypt etcd!) | Encrypted at rest by platform |
| Dynamic/short-lived secrets | Rotation only | No | **Yes (leases)** | Limited | No | OIDC for cloud creds |
| Rotation | **Built-in** | Manual | Dynamic/rotation | Rotation policies | Manual | Manual |
| Audit | CloudTrail | CloudTrail | Audit devices | Azure Monitor logs | K8s audit logs | Audit logs |
| Operational burden | Low (managed) | Low | **High** (you run it) / managed HCP | Low | Low | Low |
| Cost | Per secret + calls | Mostly free | Infra/licence | Per operations | Free | Included |
| Access model | IAM roles | IAM roles | Policies + auth methods | RBAC/managed identity | RBAC | Job/repo scope |

---

# 1️⃣6️⃣ SECRETS AND KEY MANAGEMENT CHECKLIST ✅

```
DISCOVER:  ☐ inventory all secrets/keys and owners  ☐ gitleaks/push protection on every repo  ☐ image and IaC scans for secrets
STORE:     ☐ central manager (Secrets Manager/Vault/Key Vault)  ☐ KMS CMKs with key policies, separation of duties  ☐ encryption at rest everywhere
ACCESS:    ☐ per-workload identity (roles/IRSA/OIDC)  ☐ least-privilege to specific secret ARNs/paths  ☐ MFA/approval for human access  ☐ audit logs on
USE:       ☐ fetch at runtime, cache in memory, never log  ☐ pass to containers by name/file/CSI, not baked in  ☐ BuildKit secret mounts at build time
ROTATE:    ☐ automatic rotation (30-90 days or dynamic)  ☐ rotation tested  ☐ KMS key rotation enabled  ☐ certificate automation (ACME/ACM/cert-manager)
RESPOND:   ☐ leak runbook (revoke → investigate → contain → rotate → learn)  ☐ alerts for unusual key use  ☐ offboarding revokes access
CRYPTO:    ☐ AES-256-GCM, TLS 1.2+/1.3, RSA≥3072/ECC P-256/Ed25519  ☐ Argon2id/bcrypt for passwords  ☐ no MD5/SHA-1/ECB  ☐ crypto-agility plan (PQC)
```

---

# 1️⃣7️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| Secrets in Git "temporarily" | Permanent leak | Manager + scanning; rotate if committed |
| One shared admin credential for everything | Huge blast radius | Per-app creds, dynamic secrets |
| Secrets in Docker `ENV`/`ARG` or image layers | Anyone with the image has them | Runtime injection/BuildKit secrets |
| Long-lived cloud keys in CI | Theft → account compromise | OIDC federation |
| Treating base64 as encryption | False security | KMS encryption, external secrets |
| Never rotating | Old leaks remain valid | Automatic rotation |
| Logging secrets/tokens in errors | Leak via logs/monitoring | Redaction, structured logging policies |
| Encrypting data with a hard-coded key | Key in code = no protection | KMS/Vault envelope encryption |
| Disabling/forgetting certificate renewal | Outages and insecure fallbacks | ACME/ACM/cert-manager + expiry alerts |
| Using MD5/SHA-1/unsalted hashes for passwords | Credential cracking | Argon2id/bcrypt/PBKDF2 |
| Weak key access policies (`kms:*` for everyone) | Key misuse | Separate admins/users, encryption context |
| Deleting KMS keys carelessly | Permanent data loss | Disable first, waiting period, backups |

---

# 1️⃣8️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain secrets and key management in DevSecOps. Compare AWS Secrets Manager, KMS and Vault.**

```
1. Intro: secrets (credentials, tokens, keys, certs) are the top target; lifecycle: generate-store-distribute-use-rotate-revoke-destroy + audit.
2. Rules: never in code/images/logs; secret manager; least privilege; runtime fetch; short-lived; rotation; scanning.
3. Crypto basics: symmetric vs asymmetric, hashing vs encryption vs encoding, password hashing, TLS.
4. Key management: envelope encryption diagram (KEK/DEK), KMS key types/policies/rotation.
5. Tools: Secrets Manager (rotation), Parameter Store, Vault (dynamic secrets, transit, seal/unseal), Azure Key Vault ; comparison table.
6. CI/CD and Kubernetes: Jenkins withCredentials, GitHub OIDC, External Secrets/CSI/Sealed Secrets, etcd encryption.
7. Certificates: ACM/cert-manager/Let's Encrypt, automated renewal.
8. Leak response steps ; secretless architectures ; conclusion.
```

---

# 1️⃣9️⃣ VIVA QUESTIONS (PART 6) 🎯

**Q1. What is a secret and name the lifecycle stages?** Any confidential value granting access (passwords, keys, tokens, certs); generate, store, distribute, use, rotate, revoke, destroy, with auditing.

**Q2. Why are hard-coded secrets dangerous?** They end up in Git history, images and logs, are widely copied, hard to rotate and quickly found by attackers.

**Q3. Encryption vs hashing vs encoding?** Encryption is reversible with a key (confidentiality); hashing is one-way (integrity/passwords); encoding (Base64) is reversible without a key and provides no security.

**Q4. Symmetric vs asymmetric encryption?** Symmetric uses one shared key (fast, AES); asymmetric uses a public/private pair (RSA/ECC) for key exchange, signatures and certificates.

**Q5. What is envelope encryption?** Data is encrypted with a per-object data key, and that data key is encrypted by a master key held in KMS/HSM; only the encrypted data key is stored.

**Q6. What is AWS KMS and what are key policies?** A managed service for creating and controlling cryptographic keys; key policies are resource policies defining who can administer or use a key, working with IAM.

**Q7. Secrets Manager vs Parameter Store?** Secrets Manager provides built-in rotation, versioning labels and resource policies; Parameter Store is cheaper configuration storage (SecureString) without built-in rotation.

**Q8. What does Vault provide beyond a password store?** Dynamic short-lived secrets with leases, encryption as a service (transit), PKI, identity-based auth methods, policies and audit logging.

**Q9. What are seal and unseal in Vault?** Vault starts sealed with data encrypted; unsealing reconstructs the master key via Shamir key shares or auto-unseal with a cloud KMS/HSM.

**Q10. How do you avoid storing cloud keys in GitHub Actions?** Use OIDC federation so the workflow assumes a role with short-lived credentials restricted by repo/branch claims.

**Q11. Are Kubernetes Secrets secure by default?** No, they are only base64-encoded; enable etcd encryption (KMS), restrict RBAC and use external secret managers or CSI.

**Q12. How should passwords be stored?** Salted, slow, adaptive hashes such as Argon2id, bcrypt or PBKDF2, never plaintext, MD5 or SHA-1.

**Q13. Why automate certificate renewal?** Certificate lifetimes are shrinking and manual renewal causes outages; ACME, ACM and cert-manager automate issuance and renewal.

**Q14. What do you do when a secret leaks?** Revoke/rotate immediately, investigate usage in logs, contain, remove persistence, purge from history if needed, redeploy with new secrets and fix the root cause.

**Q15. What is a secretless architecture?** Using platform identity (roles, workload identity, OIDC, mTLS) so workloads get short-lived credentials without stored long-term secrets.

---

# 🧠 PART 6 MASTER SHEET

```
SECRETS: credentials, API keys/tokens, crypto keys, certs, sensitive config ; sprawl: code, Git history, Docker layers, logs, state files, chat
LIFECYCLE: generate → store → distribute → use → rotate → revoke → destroy (+ audit) ; RULES: never in code/images/logs · manager · least privilege · runtime fetch · short-lived · rotate · scan · prefer identity
CRYPTO: AES-256-GCM (symmetric) · RSA≥3072/ECC P-256/Ed25519 (asymmetric) · SHA-256 (hash) · HMAC · signatures ; MD5/SHA-1 broken ; password hash: Argon2id/bcrypt/PBKDF2 + salt ;
        encryption ≠ hashing ≠ encoding (base64) ; TLS 1.2/1.3 + ECDHE ; mTLS ; PQC (NIST 2024) → crypto-agility
KEY MGMT: envelope encryption (KEK in KMS/HSM wraps DEK; data encrypted locally) · rotation · separation of duties · HSM/FIPS · crypto-shredding
KMS: AWS owned / managed / customer managed (CMK) ; symmetric/asymmetric/HMAC/multi-Region ; key policy + IAM + grants ; encryption context ; enable-key-rotation ; deletion 7-30 day wait ; encrypt ≤ 4 KB, generate-data-key for big data
SECRETS MANAGER: KMS-encrypted, rotation (Lambda; built-in RDS), AWSCURRENT/AWSPREVIOUS ; SSM Parameter Store: config + SecureString, no rotation ; RDS manage_master_user_password
VAULT: sealed/unsealed (Shamir/auto-unseal) · auth methods (AppRole, K8s, AWS, OIDC) · policies (HCL) · engines (KV, database dynamic, AWS, PKI, transit) · leases · audit ; BSL licence → OpenBao fork
CI/CD: Jenkins withCredentials (single quotes, pass by name) · GitHub OIDC trust policy (aud + sub) · masked/protected vars ; IaC: state holds secrets → protect, use managed secrets
KUBERNETES: etcd KMS encryption · RBAC · External Secrets Operator / CSI driver / Sealed Secrets / SOPS · files not env
CERTS: PKI chain · ACM / Let's Encrypt (ACME) / cert-manager · shorter lifetimes (≈200 days in 2026 → 47 days later) → automate + expiry alerts
LEAK RESPONSE: revoke/rotate → scope exposure → check logs → contain → eradicate → recover → postmortem ; removing from latest commit ≠ fixed
SECRETLESS: instance roles, IRSA/Pod Identity, OIDC for CI, IAM DB auth, SPIFFE/mTLS, SSO + passkeys ; "secret zero" solved by platform identity
```

---

## 🫡 PART 6 STATUS

You can now explain secrets and key management end to end: cryptography basics, KMS envelope encryption (tested demo), Secrets Manager vs Parameter Store, Vault (dynamic secrets, transit), CI/CD and Kubernetes secret handling, certificate automation, leak response and secretless architectures.

**STOP here.** Next up:

> **PART 7 — Emerging Trends in DevOps Security (SBOM/SLSA/Sigstore, zero trust, AI security, CNAPP, post-quantum, regulation) 🔮**
