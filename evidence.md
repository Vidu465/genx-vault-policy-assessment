# Verification Evidence – HashiCorp Vault Least-Privilege Policy

This document contains the results of the permission tests performed for the assessment.

All tests were performed using a local Vault development server and dummy secret values. The actual root and restricted token values have been excluded.

# 1. Restricted Token Policy Assignment

After creating the restricted token, I checked its assigned policies.

The response confirmed that only the intended policy was attached:

```
token_policies       ["demo-a-reader"]
identity_policies   []
policies            ["demo-a-reader"]
```

# 2. Secret Permission Tests

# Before creating the secrets

**Actual terminal output – Create `demo-a`:**

```
Code: 403. Errors:

* 1 error occurred:
        * permission denied
```

**Actual terminal output – Create `demo-b`:**

```
Code: 403. Errors:

* 1 error occurred:
        * permission denied
```

I attempted to create both secrets using the restricted token.

 Operation              Result 

Create `demo-a`         HTTP 403 – Permission denied 
Create `demo-b`         HTTP 403 – Permission denied 

Both operations were denied as expected.

# After creating the secrets using root

**Actual terminal output – Read `demo-a` successfully:**

```
=== Secret Path ===
secret/data/demo-a

= Metadata =
version            1

= Data =
Key      Value
---      -----
value    dummy
```

**Actual terminal output – Read `demo-b` denied:**

```
URL: GET http://127.0.0.1:8200/v1/secret/data/demo-b
Code: 403. Errors:

* 1 error occurred:
        * permission denied
```

**Update attempts:**

Both update attempts (`demo-a` and `demo-b`) returned:

```
Code: 403. Errors:

* 1 error occurred:
        * permission denied
```

I switched back to the restricted token and tested read and update permissions.

 Operation            Result 

Read `demo-a`        Successful 
Read `demo-b`        HTTP 403 – Permission denied 
Update `demo-a`      HTTP 403 – Permission denied 
Update `demo-b`      HTTP 403 – Permission denied 

The restricted token could read `demo-a`, but it could not access `demo-b` or modify either secret.

# 3. ACL Policy Administration Tests

I created a temporary policy named `assessment-existing` using the root token. I then performed the following operations using the restricted token.

Operation                            Result 

List ACL policies                   HTTP 403 – Permission denied 
Read `assessment-existing`          HTTP 403 – Permission denied 
Create `assessment-new`             HTTP 403 – Permission denied 
Update `assessment-existing`        HTTP 403 – Permission denied 
Delete `assessment-existing`        HTTP 403 – Permission denied 

**Actual terminal output – ACL administration denial:**

```
HTTP/1.1 403 Forbidden

{"errors":["1 error occurred:\n\t* permission denied\n\n"]}
```

The same HTTP 403 permission-denied response was received for all five ACL operations:

- LIST ACL policies
- GET `assessment-existing`
- POST `assessment-new`
- POST `assessment-existing`
- DELETE `assessment-existing`

All five operations were denied as expected.

# 4. Final Result

The verification confirmed that the `demo-a-reader` policy provides the required read-only access to `demo-a`.

The restricted token cannot create or update secrets, access `demo-b`, or manage Vault ACL policies.

No actual credentials or token values were included in this evidence.