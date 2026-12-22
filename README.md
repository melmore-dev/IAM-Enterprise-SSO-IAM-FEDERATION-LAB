# Enterprise SSO & Automated Identity Federation Lab
**Microsoft Entra ID → AWS IAM Identity Center (SAML 2.0 & SCIM 2.0)**

## Executive Summary
Architected and deployed an enterprise Identity and Access Management (IAM) federation lab integrating **Microsoft Entra ID** (Identity Provider) with **AWS IAM Identity Center** (Service Provider). This solution eliminates static AWS IAM access keys in favor of short-lived, federated AWS STS credentials, automated Joiner-Mover-Leaver (JML) lifecycle management, least-privilege Role-Based Access Control (RBAC), Multi-Factor Authentication (MFA), and cross-platform audit traceability.

### Key Architectural Outcomes
* **Eliminated Static Credentials:** Replaced long-lived IAM user keys with **SAML 2.0** federated authentication and 1-hour temporary AWS STS role sessions (`AssumeRoleWithSAML`).
* **Automated Lifecycle Governance:** Configured **SCIM 2.0** provisioning to automatically create, update, and deprovision AWS access directly from Entra ID security groups.
* **Enforced Least Privilege & Zero Trust:** Built custom inline permission sets with explicit `Deny` guardrails and enforced tenant-wide **MFA** via Entra ID Security Defaults.
* **Verified Audit Non-Repudiation:** Validated federated identity attribution in **AWS CloudTrail**, mapping temporary STS sessions directly back to individual Entra ID User Principal Names (UPNs).

---

## Architecture & Federation Flow

```mermaid
flowchart LR
    subgraph Entra["Microsoft Entra ID (IdP)"]
        User["Test User & Contractor<br/>(UPN + Given/Surname)"]
        Group["Security Group<br/>(AWS-Administrators)"]
        MFA["Security Defaults<br/>(MFA Enforcement)"]
        SCIM_Out["SCIM 2.0 Engine"]
        SAML_IdP["SAML 2.0 IdP"]
        User --> Group
        User --> MFA --> SAML_IdP
        Group --> SCIM_Out
    end

    subgraph AWS["AWS IAM Identity Center (SP)"]
        SCIM_In["SCIM Endpoint"]
        SAML_SP["SAML SP (IPv4-only)"]
        PermSet["Permission Set<br/>(S3-Auditor-LeastPrivilege)"]
        STS["AWS STS<br/>(1-Hr Temporary Role)"]
        CloudTrail["AWS CloudTrail<br/>(AssumeRoleWithSAML)"]
        
        SCIM_Out -->|"1. Automated JML Sync"| SCIM_In
        SAML_IdP <-->|"2. SAML 2.0 Assertion"| SAML_SP
        SAML_SP --> PermSet --> STS --> CloudTrail
    end
```

---

## Engineering Troubleshooting & Resolution Log

| Issue / Error | Root Cause | Resolution |
| :--- | :--- | :--- |
| **`AADSTS700016`**<br>Application identifier not found in tenant | AWS exposes both Dual-stack and IPv4-only metadata; Entra's gallery template retained a conflicting default Entity ID alongside the custom AWS Issuer URL. | Standardized on AWS **IPv4-only** Service Provider metadata (`Issuer URL` and `ACS URL`), removed conflicting placeholder identifiers in Entra ID, and verified exact string parity. |
| **HTTP `403 Forbidden`**<br>Post-SAML login rejection | SAML authentication succeeded at Entra ID, but AWS lacked a matching directory user with a `Username` matching the incoming SAML `NameID` (Entra UPN) and an active account assignment. | Aligned SAML Subject mapping with the Entra UPN, completed SCIM user synchronization, and bound the user/group to a Permission Set on the target AWS account. |
| **SCIM `400 BadRequest`**<br>`"detail":"name: The attribute name is required"` | Entra ID permits user creation with only a `DisplayName`, whereas the AWS SCIM 2.0 endpoint strictly enforces non-null `givenName` and `surname` attributes. | Populated First Name (`givenName`) and Last Name (`surname`) attributes in Entra ID and re-triggered on-demand SCIM provisioning (`201 Created`). |
| **Conditional Access Gated**<br>Custom policies unavailable on Free tier | Canceling the Entra ID P2 trial reverted the tenant to the Entra ID Free tier, disabling custom Conditional Access policy creation. | Evaluated licensing trade-offs and enabled **Entra ID Security Defaults**, enforcing mandatory MFA for all federated AWS SSO logins at zero licensing cost. |

---

## Implementation Phases & Verification Artifacts

<details>
<summary><strong>Phase 1: SAML 2.0 Federation & SCIM 2.0 Joiner-Mover-Leaver (JML)</strong></summary>

* Configured bidirectional XML metadata trust between Microsoft Entra ID and AWS IAM Identity Center (`us-east-1`).
* Validated automated Joiner provisioning (`contractor1` created via SCIM `201 Created`) and automated Leaver deprovisioning upon Entra group removal/account disablement.

![SCIM Provisioning Logs](assets/phase1-scim-logs.png)

</details>

<details>
<summary><strong>Phase 2: Least-Privilege RBAC & Explicit Deny Guardrails</strong></summary>

* Created custom permission set `S3-Auditor-LeastPrivilege` with a 1-hour STS session duration.
* Verified read-only bucket visibility alongside explicit `AccessDenied` enforcement on destructive S3 actions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadOnly",
      "Effect": "Allow",
      "Action": [
        "s3:Get*",
        "s3:List*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyS3DestructiveActions",
      "Effect": "Deny",
      "Action": [
        "s3:CreateBucket",
        "s3:DeleteBucket",
        "s3:DeleteObject",
        "s3:PutObject"
      ],
      "Resource": "*"
    }
  ]
}
```

![AWS Access Portal Roles](assets/phase2-access-portal.png)
![S3 Explicit Deny Guardrail](assets/phase2-s3-access-denied.png)

</details>

<details>
<summary><strong>Phase 3: Zero Trust MFA Enforcement (Entra Security Defaults)</strong></summary>

* Enabled tenant-wide **Security Defaults** in Microsoft Entra ID to enforce mandatory Multi-Factor Authentication prior to SAML token issuance.
* Verified MFA challenge completion in Entra ID Sign-in logs.

![Entra Security Defaults Enabled](assets/phase3-security-defaults.png)
![Entra MFA Sign-in Logs](assets/phase3-mfa-signin-log.png)

</details>

<details>
<summary><strong>Phase 4: Federated Audit Traceability (AWS CloudTrail)</strong></summary>

* Inspected `AssumeRoleWithSAML` and API audit logs in AWS CloudTrail (`us-east-1`).
* Confirmed non-repudiation via `userIdentity.principalId`, tying the temporary `AWSReservedSSO` role session directly back to the federated Entra ID UPN.

![CloudTrail Federated Attribution](assets/phase4-cloudtrail-audit.png)

</details>
