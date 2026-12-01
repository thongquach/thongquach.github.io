---
date: 2026-02-25
tags:
  - CI and tooling
---

# Feature environments: spinning up a full four-service preview env

**Date:** 2026-02-25

Some features need all four services running together: legacy front end (FEv1), legacy back end (BEv1), new front end (FEv2, the merchant portal) and new back end (BEv2). The internal feature-environment guide only covered pairs, so this note documents the full set and a rule that needed changing.

## The problem

- The guide described how to create `fe1+be1`, `fe1+be2` or `fe2` (merchant portal) separately, but not all four at once. Features such as the operator report and the new inbox need all four.
- It could be done with four manual steps on different branches.
- The automatic deletion rule (10 days) only looked at back-end pushes. An environment was deleted after 10 days without a back-end push, even when front-end changes were being pushed.

Requests to the SRE team: add the four-service guide to the feature-environment doc, and make the 10-day rule consider both front-end and back-end branches.

```mermaid
flowchart TD
    S1["1. FEv1 temp build + BEv2"] --> S3
    S2["2. FEv1 + BEv1"] --> S3
    S3["3. FEv2 merchant portal, pointed at the env URLs"] --> S4
    S4["4. Deploy FEv1 and FEv2 on Amplify"] --> S5
    S5["5. Infra team: domain mapping and env variables"]
```

*Order of the manual steps; step 3 needs the URLs produced by steps 1 and 2.*

## Redeploying an environment: the manual steps

Each step starts a CodeBuild project with environment-variable overrides. Names below are placeholders.

**1. Front-end v1 temp build plus BEv2** (no need to run an Amplify deployment):

```
codebuild start-build --project-name <feat-env-deployment-project> --region <region> \
  --environment-variables-override \
  name=FEATURE_NAME,value=<env>-be2 \
  name=USER,value=<user> \
  name=FE_BRANCH_NAME,value=<fe1-temp-branch> \
  name=BEV2_BRANCH_NAME,value=<be2-branch> \
  name=ENV,value=prod \
  name=REGION,value=us
```

**2. FEv1 plus BEv1:**

```
codebuild start-build --project-name <feat-env-deployment-project> --region <region> \
  --environment-variables-override \
  name=FEATURE_NAME,value=<env>-fe1-be1 \
  name=USER,value=<user> \
  name=FE_BRANCH_NAME,value=<fe1-branch> \
  name=BE_BRANCH_NAME,value=<be1-branch> \
  name=ENV,value=prod \
  name=REGION,value=us
```

**3. FEv2 (merchant portal)**, pointing at the URLs of the environments from steps 1 and 2:

```
codebuild start-build --project-name <feat-env-deployment-project> --region <region> \
  --environment-variables-override \
  name=FEATURE_NAME,value=<env>-fe2 \
  name=USER,value=<user> \
  name=MP_BRANCH_NAME,value=<fe2-branch> \
  name=ENV,value=prod \
  name=REGION,value=us \
  name=MP_API_BASE_URL,value=<be1-env-api-url> \
  name=MP_API_BASE_URL_V2,value=<be2-env-api-url> \
  name=MP_FE_V1_ORIGIN,value=<fe1-env-url>
```

**4. Deploy FEv1 and FEv2 on Amplify.**

**5. Ask the infra team to:**

- Map FEv1 to the company domain.
- Update these FEv1 environment variables: `REACT_APP_MERCHANT_PORTAL_ORIGIN` and `REACT_APP_API_BASE_URL_V2`.

## Outcome

- The SRE team changed the deletion rule on 2026-02-25 so that front-end activity counts.
- On 2026-03-06 they announced that all components (FEv1, back end, BEv2, merchant portal and customer pages) can be created under a single feature-environment command, which supersedes the manual steps above.

Sources: posted 2026-02-25 in the internal general engineering Slack channel (outcome added from the SRE team's later announcements).
