---
date: 2026-08-21
tags:
  - Architecture
---

# SaaS SSO case study: how Datadog, Slack and Atlassian model login methods and auth policy

**Date:** 2026-08-21

Research into how three SaaS products separate user identity, organization membership and authentication policy, based on public documentation.

> This is an interpretation of documented external behavior, not any vendor's internal schema.

## Key findings

- **Google login works for both Gmail and Google Workspace accounts.** `bob@gmail.com` and `alice@acme.com` can both use "Sign in with Google". A company email address does not mean the user is on enterprise SSO.
- **Enterprise SSO is a separate setup.** It exists only when an organization configures an identity provider (Google Workspace, Okta, Entra ID) through SAML.
- **SSO and non-SSO users can coexist in one organization.** The organization sets default login methods and makes exceptions for specific users.
- **Authenticating is not the same as being a member.** The user normally still has to be invited or provisioned into the organization.
- **The core pattern:** keep separate who the user is, which organization they belong to, and how that organization lets them sign in.

## 1. Datadog login methods

| Login method | Identity authority | Typical use |
| --- | --- | --- |
| Username + password | Datadog | Local authentication |
| Sign in with Google | Google | Federated Google login |
| Sign in with SAML | Customer-configured IdP | Enterprise SSO |

New organizations start with password and Google enabled. After SAML is configured it can be enabled too. At least one default method must remain enabled.

## 2. Login flow (conceptual)

Public docs describe behavior and policy, not the internal processing order, so this diagram is a model.

```mermaid
flowchart TD
    A["User wants to access an organization"] --> B["Organization / user has permitted login methods"]
    B --> C{"Chosen method permitted?"}
    C -->|No| D["Require a permitted login method"]
    C -->|Yes| E{"Authenticate using chosen method"}
    E -->|Password| F["Datadog authentication"]
    E -->|Google| G["Google identity"]
    E -->|SAML| H["Organization IdP"]
    F --> I["Authenticated user"]
    G --> I
    H --> I
    I --> J["Access organization subject to membership / provisioning"]
```

## 3. Google login: Gmail vs Google Workspace

The documented model has no separate "Gmail login" and "Workspace login" categories. Both are Google identities when using Sign in with Google.

A common misconception is:

```txt
@gmail.com            -> Google login
@company.com (Workspace) -> SAML SSO
```

That is not a safe mental model. The enterprise relationship is created when the customer configures an IdP for the organization. Datadog supports Google as a SAML IdP alongside Okta and Microsoft Entra ID.

```mermaid
flowchart LR
    G1["bob@gmail.com<br>Personal Google"] --> GL["Sign in with Google"]
    G2["alice@acme.com<br>Google Workspace"] --> GL
    GL --> DD["Datadog"]
    ACME["ACME Organization"] --> SSO["Configured SAML connection"]
    SSO --> GIDP["Google Workspace as ACME IdP"]
    GIDP --> DD
```

Account type, identity provider, protocol and organization policy are four separate concepts.

## 4. SAML Strict

SAML Strict is implemented through login-method policy: an administrator disables the other default methods so SAML is the required path.

```txt
Organization: ACME
Password  OFF
Google    OFF
SAML      ON
-> default behavior = SAML only
```

Under SAML Strict, password and Google login do not work by default, but administrators can configure per-user exceptions.

## 5. Mixed SSO and non-SSO users in one organization

Datadog supports organization defaults plus per-user login-method overrides.

```mermaid
flowchart TD
    O["ACME Organization"] --> P["Default: SAML only"]
    P --> A["Alice<br>uses default"]
    P --> B["Bob<br>has override"]
    P --> C["Charlie<br>uses default"]
    A --> AS["SAML"]
    B --> BS["SAML + Password / another allowed method"]
    C --> CS["SAML"]
```

| User | Org default | User override | Effective login |
| --- | --- | --- | --- |
| Alice | SAML only | None | SAML |
| Charlie | SAML only | None | SAML |
| Bob | SAML only | Password enabled | SAML + Password |

Emergency password access is a documented use of this mechanism. It is best understood as a user-specific login-method policy, not an `SSO exempt = true` flag.

## 6. External users and SSO-exempt users

"Guest" is not presented as a first-class Datadog authentication concept. This section derives an implication from the documented invitation and per-user override behavior.

```txt
Guest / member type     -> authorization relationship
Google / SAML / password -> authentication method
SSO exemption           -> authentication policy override
```

An organization could be SAML-only by default while an invited external user is explicitly allowed Google login through an override. For normal login methods the login email must match a user invited to the organization, so Google authentication alone does not grant membership. The exception is SAML with Just-in-Time provisioning, where a valid SAML login can create the user on first login.

## 7. One user, multiple login methods

```txt
         User
     alice@acme.com
          |
   +------+------+
   |      |      |
Password Google SAML
```

This is better than assuming each method maps to a different account. The internal identity-linking implementation is not public.

## 8. Multiple organizations

A user can belong to several organizations, needs a valid session for each, and must satisfy the authentication requirement of the organization being entered.

```mermaid
flowchart LR
    U["Same User"] --> OA["Org A<br>Google allowed"]
    U --> OB["Org B<br>SAML Strict"]
    OA --> GA["Google login/session"]
    OB --> SA["SAML login/session"]
```

**Authentication policy belongs to the organization context, not permanently to the global user identity.**

## 9. Multiple enterprise IdPs

Datadog enterprise customers can configure up to three SAML providers in one organization, for example for IdP migration, mergers or contractor onboarding. All users can see the configured IdPs; assigning user groups to specific SAML configurations is not documented.

## 10. Conceptual model

An inferred architecture, not Datadog's schema.

```mermaid
flowchart TD
    U["User Identity"] --> M["Organization Membership"]
    M --> O["Organization"]
    O --> D["Default Login Methods"]
    M --> X["Optional User Override"]
    D --> E["Effective Login Methods"]
    X --> E
    E --> P["Password"]
    E --> G["Google"]
    E --> S["SAML"]
```

## 11. Findings for SaaS architecture

1. Identity is not the same as authentication method; one user may have several.
2. Google Workspace does not inherently mean SAML. Enterprise SSO needs organization-controlled trust and configuration.
3. Model enterprise SSO as **organization policy**, not `user.isSSO = true`.
4. Keep protocol and policy separate. Enterprise SSO may use SAML or OIDC.
5. Per-user overrides solve mixed cases such as emergency access and controlled exemptions.
6. Authentication and authorization are different layers.
7. Multi-organization users may need a different authentication path per organization.

## 12. Comparison with other vendors

| Vendor | SSO scope | Mixed SSO / non-SSO in one org? | External / guest handling | Pattern |
| --- | --- | --- | --- | --- |
| Datadog | Organization login-method policy | Yes: org defaults + per-user override | Externals still need membership; exceptions via overrides | Per-user effective methods |
| Slack | Workspace / Enterprise org SAML policy | Yes: SSO can be partially required | Recommends partial enforcement so guests can keep email + password | Guest exemption is an explicit use case |
| Atlassian Cloud | Authentication policies assigned to sets of managed users | Yes: several policies coexist | External users have their own security policies (SSO, one-time passcode, or none) | Policy groups are first-class |

### Slack: partial SSO enforcement for guests

Slack supports SAML at workspace or Enterprise organization level, and recommends **partially required SSO** when guests exist so they can still sign in with email and password.

```txt
Slack workspace / enterprise org
   |- regular members -> SAML required
   |- guests          -> email/password allowed
```

Slack also distinguishes Google Auth over OAuth 2.0 from Google SAML over SAML 2.0, confirming that "a Google identity" and "an enterprise SAML connection" are different mechanisms. Compared with Datadog, Slack documents the guest case directly as an enforcement option, while Datadog exposes the more general user-level override.

### Atlassian Cloud: multiple authentication policies

An organization creates several authentication policies, assigns different sets of users to each, and enforces different settings (SAML, Google Workspace SSO) per policy.

```txt
Atlassian organization
   |- Policy A: SSO enforced      -> employees
   |- Policy B: SSO not enforced  -> selected users
```

Atlassian warns that enforcing SSO for users who do not exist in the IdP locks them out; those users should sit in a policy that does not require SSO. External users have a separate security-policy layer (require SAML, a one-time passcode, or nothing extra), with multiple policies possible, including by email domain. Compared with Datadog, Atlassian uses explicit policy groups instead of defaults plus individual overrides.

### Cross-vendor takeaway

No universal rule says a company-domain account must use enterprise SSO while a Gmail account uses Google login. The useful abstraction is:

```txt
AuthenticationPolicy
    scoped to tenant / organization
    applied to membership or user set
    determines allowed / required login methods
```

External users, break-glass users, contractors and migration cohorts are then represented through policy membership or a controlled override, without making those categories authentication methods themselves.

## References (public documentation)

- Datadog: Configuring Login Methods, User Management, Single Sign On With SAML, Google SAML IdP, Organization Settings, Switching Between Organizations, Configuring SAML (docs.datadoghq.com, account management section)
- Slack Help Center: Set up SAML single sign-on; Google Workspace single sign-on
- Atlassian Support: Understand authentication policies; Authentication policy settings; External user security policies

Sources: internal Notion research page, last edited 2026-08-21.
