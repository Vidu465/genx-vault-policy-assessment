# HashiCorp Vault – Least-Privilege Access Policy

# 1. Overview

This assessment focuses on correcting an overly broad HashiCorp Vault ACL policy.

A deployment job only needs to read one application's credentials from Vault. I created a least-privilege policy named demo-a-reader, which grants read-only access to demo-a without granting unnecessary permissions to other secrets or Vault resources.

# 2. Environment Setup

The assessment was performed locally using Windows PowerShell.

Component        Details 

Vault version   -  2.2.2 
Server mode     -  Development 
Vault address   - `http://127.0.0.1:8200` 
Secrets engine  -  KV Version 2 
Mount path      - `secret/` 
Test secrets    - `demo-a`, `demo-b` 
Shell           -  Windows PowerShell 

The Vault server was started with:

"vault server -dev"


I configured the Vault address in the test terminal:

```
$env:VAULT_ADDR = "http://127.0.0.1:8200"
```

Using the root token, I checked the mounted secrets engine with:

```
vault secrets list -detailed
```

The output confirmed that `secret/` was mounted as KV Version 2 (`version: 2`).

I also confirmed that both test secret paths were absent before running the initial creation-denial checks.

# 3. Policy Decision

The inherited policy was:

```
path "secret/data/*" {
  capabilities = ["read", "update"]
}
```
The wildcard (*) matched every secret data path under the secret/ mount. This allowed reading and updating existing secrets beyond the deployment job's requirements.

The update capability does not grant first-time secret creation. Vault requires the create capability for that operation.

I replaced the inherited policy with:

```
path "secret/data/demo-a" {
  capabilities = ["read"]
}
```
The corrected policy is saved in demo-a-reader.hcl.

This grants only read access to the exact KV v2 data path for demo-a. It does not grant access to demo-b, permission to create or update secrets, or ACL administration permissions.

KV Version 2 Path

The KV CLI uses a simplified path:

```
vault kv get -mount=secret demo-a
```
The corresponding KV v2 data path used in ACL policies and API requests is:

secret/data/demo-a

# 4. Token Creation and Verification

Using the root token, I installed the corrected policy and created the restricted token using the exact command required by the assessment:

```
vault policy write demo-a-reader .\demo-a-reader.hcl
vault token create -policy=demo-a-reader -no-default-policy
```
I inspected the token creation response locally and confirmed that only demo-a-reader was assigned, with no default or identity policies.

The actual token values were excluded from the submitted files.

All evaluated permission checks were performed using the restricted token. The root token was used only for environment preparation, policy installation, token creation and test-data setup.

Verification Results

The restricted token successfully read the existing demo-a secret.

The following operations were denied with authorization errors:

Creating demo-a and demo-b before either secret existed.

Reading demo-b.

Updating either existing secret.

Listing ACL policies.

Reading the existing assessment-existing policy.

Creating the assessment-new policy.

Updating or deleting assessment-existing.

For ACL administration tests, assessment-existing was created using the root token, while assessment-new was left absent.

Detailed test results, redacted terminal output and repeatable Windows PowerShell commands are provided in evidence.md.


# 5. Limitations

This assessment uses Vault development mode to focus on ACL policy behaviour.

Development mode is intended for testing. It uses in-memory storage, so data is lost when the server stops or restarts. It is not a persistent or production-ready Vault deployment.

Production environments would need additional configuration for areas such as persistent storage, TLS, audit logging, high availability, and authentication.

These areas were not implemented because the assessment specifically focuses on the access-control decision.

# 6. Conclusion

The inherited policy provided more access than the deployment job required. I replaced it with a narrowly scoped policy that grants read-only access to `secret/data/demo-a`.

The permission tests confirmed that the restricted token can read `demo-a` but cannot read or modify `demo-b`, write to either secret, or perform ACL policy administration.

This achieves the intended least privilege access without exposing unnecessary permissions or credentials.

