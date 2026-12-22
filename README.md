Enterprise SSO & Automated Identity Federation Lab

Microsoft Entra ID → AWS IAM Identity Center (SAML 2.0 & SCIM 2.0)

Executive Summary

Architected and deployed an enterprise Identity and Access Management (IAM) federation lab integrating Microsoft Entra ID (Identity Provider) with AWS IAM Identity Center (Service Provider). This solution eliminates static AWS IAM access keys in favor of short-lived, federated AWS STS credentials, automated Joiner-Mover-Leaver (JML) lifecycle management, least-privilege Role-Based Access Control (RBAC), Multi-Factor Authentication (MFA), and cross-platform audit traceability.

Key Architectural Outcomes

• Eliminated Static Credentials: Replaced long-lived IAM user keys with SAML 2.0 federated authentication and 1-hour temporary AWS STS role sessions (AssumeRoleWithSAML).
• Automated Lifecycle Governance: Configured SCIM 2.0 provisioning to automatically create, update, and deprovision AWS access directly from Entra ID security groups.
• Enforced Least Privilege & Zero Trust: Built custom inline permission sets with explicit Deny guardrails and enforced tenant-wide MFA via Entra ID Security Defaults.
• Verified Audit Non-Repudiation: Validated federated identity attribution in AWS CloudTrail, mapping temporary STS sessions directly back to individual Entra ID User Principal Names (UPNs).

Architecture & Federation Flow

Show Code
Download diagram SVG

Engineering Troubleshooting & Resolution Log


Issue / Error	Root Cause	Resolution
AADSTS700016
Application identifier not found in tenant
	AWS exposes both Dual-stack and IPv4-only metadata; Entra's gallery template retained a conflicting default Entity ID alongside the custom AWS Issuer URL.	Standardized on AWS IPv4-only Service Provider metadata (Issuer URL and ACS URL), removed conflicting placeholder identifiers in Entra ID, and verified exact string parity.
HTTP 403 Forbidden
Post-SAML login rejection
	SAML authentication succeeded at Entra ID, but AWS lacked a matching directory user with a Username matching the incoming SAML NameID (Entra UPN) and an active account assignment.	Aligned SAML Subject mapping with the Entra UPN, completed SCIM user synchronization, and bound the user/group to a Permission Set on the target AWS account.
SCIM 400 BadRequest
"detail":"name: The attribute name is required"
	Entra ID permits user creation with only a DisplayName, whereas the AWS SCIM 2.0 endpoint strictly enforces non-null givenName and surname attributes.	Populated First Name (givenName) and Last Name (surname) attributes in Entra ID and re-triggered on-demand SCIM provisioning (201 Created).
Conditional Access Gated
Custom policies unavailable on Free tier
	Canceling the Entra ID P2 trial reverted the tenant to the Entra ID Free tier, disabling custom Conditional Access policy creation.	Evaluated licensing trade-offs and enabled Entra ID Security Defaults, enforcing mandatory MFA for all federated AWS SSO logins at zero licensing cost.

Engineering Troubleshooting & Resolution LogExport to Sheets

Implementation Phases & Verification Artifacts
