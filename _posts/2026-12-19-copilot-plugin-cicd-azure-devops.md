---
layout: post
title: "Continuous deployment for Copilot plugins with Azure DevOps"
date: 2026-12-19 07:00:00 +0400
description: "Validate and submit Copilot plugin packages to the Microsoft 365 catalog from Azure DevOps, with approvals, release tracking and rollback."
tags: [copilot, azure-devops, microsoft-365, ci-cd]
---


Releasing a Copilot plugin by hand works for the first version. By the tenth, someone has uploaded the wrong ZIP, skipped a check, or lost track of which version is live. This post walks through a pipeline that takes versioned plugin ZIPs from an Azure DevOps repo, validates them, and submits them to the Microsoft 365 organization catalog, with an approval gate and a release record for every plugin.

The pipeline does not replace tenant governance. It submits packages as **pending**; a Microsoft 365 administrator still decides what gets published. An optional beta Graph API can automate that last step, and the post covers when it is safe to use it.

## How the pipeline fits together

![A plugin ZIP reaches users only after two approvals]({{ "/assets/images/release-flow.png" | relative_url }})

The release owner approves in Azure DevOps; the tenant admin approves in Microsoft 365. Each new version replaces the live one under the same package ID.

| Component | Responsibility |
| --- | --- |
| Azure DevOps Repos | Stores the plugin ZIPs and `azure-pipelines.yml` |
| Azure Pipelines | Runs the stages and keeps the evidence |
| Work IQ Dev Tools (WIQD) | Validates and submits each ZIP |
| Microsoft 365 organization catalog | Holds pending and published plugin versions |
| Agent 365 Package Management API | Optional beta publishing; doesn’t upload ZIPs |

## Prerequisites and ownership

Five roles need to sign up before any YAML runs. Settle these first; most stalled rollouts stall here, not in the pipeline.

| Owner | Provides |
| --- | --- |
| Azure DevOps project admin | Private project, Git repo, pipeline rights, environment approval checks |
| Microsoft 365 tenant admin | Tenant ID, catalog publishing access, delegated consent, the approval process |
| Plugin developer | Versioned ZIP with a root `manifest.json`, test evidence, a stable app ID |
| Security team | Approved authentication method, secret store, Conditional Access review |
| Release owner | Approved ZIP list with SHA-256 hashes, rollback and verification owner |

The build agent needs Node.js 24.15.0 or newer, PowerShell 7, and a pinned, approved version of the `@microsoft/wiqd` CLI. Decide up front whether you use Microsoft-hosted agents or a self-hosted pool, and whether npm installs come from the public registry or an internal feed.

Pick the release model too. **Release only** suits ZIPs that were built, tested and signed off elsewhere. **Validate and release** revalidates each ZIP before submission. A **full pipeline** builds from source. This post covers validate and release.

## Step 1: Create the repository and protect main

A commit to `main` triggers a release, so `main` needs the same protection as production.

1. In Azure DevOps, create a **private** project, for example `Copilot-Plugin-Deployment`, and initialize its Git repo.
2. Add the folder `plugins/packages/` and commit your plugin ZIPs there, one ZIP per plugin.
3. Commit `azure-pipelines.yml` to the repo root.
4. Under **Repos > Branches > main > Branch policies**, require pull requests, at least one reviewer, and a successful build.
5. Add the release owners as required reviewers for `plugins/packages/`, so no ZIP reaches `main` without their approval.

```
Copilot-Plugin-Deployment/
  azure-pipelines.yml
  plugins/
    packages/
      HR-Helpdesk.zip
      Finance-Agent.zip
      IT-Support.zip
```

A valid plugin ZIP is more than a ZIP with a `manifest.json` at its root. Its manifest schema, components and dependencies must match the target Copilot experience. The root manifest check is a first gate, not certification.

Keep two things fixed for the life of each plugin: the **manifest ID**, and a **version that only goes up**. If the ID changes, the catalog treats the release as a brand-new plugin and users see two entries.

## Step 2: Create the approval environment before the pipeline

Create the environment first. If the YAML refers to an environment that doesn’t exist yet, Azure DevOps creates it on the first run with **no approvals**, and your first release goes out unchecked.

1. Go to **Pipelines > Environments > New environment**.
2. Name it `copilot-plugin-release`, choose **None** as the resource type, and select **Create**.
3. Open it, select **Approvals and checks**, and add **Approvals** with the authorized release owners.
4. Set instructions and a timeout that fit your change process.
5. Add an **Exclusive lock** check, so two runs can never submit at the same time.

This approval belongs to Azure DevOps and is separate from Microsoft 365 catalog approval. Changing Azure DevOps permissions never grants anyone publication rights in the tenant.

## Step 3: Configure variables and credentials

The pipeline authenticates to the tenant with a refresh token issued to an approved publishing identity. Store it in Azure Key Vault and link it through a variable group, rather than as a plain pipeline variable.

1. Create a variable group, for example `copilot-plugin-release`, linked to your Key Vault.
2. Add `WIQD_VERSION` with an exact approved version, never `latest`.
3. Add `M365_TENANT_ID` with the target Microsoft Entra tenant GUID.
4. Get the refresh token by running the WIQD sign-in on a trusted machine, following the [WIQD CI/CD authentication guide](https://microsoft.github.io/wiqd/getting-started/ci-cd-authentication/). Document who runs it, on which machine, and how the token reaches Key Vault.
5. Store it as the secret `M365_REFRESH_TOKEN`. Map it into the job’s environment, never into command-line arguments or logs.
6. Don’t set `M365_ACCOUNT_NAME` or `M365_ACCOUNT_PASSWORD` alongside the token, and never use a personal password as an unattended workaround.
7. Confirm the publishing identity has the delegated permissions and tenant consent it needs. Access to Azure DevOps alone is not enough.

Plan the token’s renewal on day one: record when it expires, who renews it, and add an alert before that date. An expired token is the most common reason a pipeline that worked last month suddenly fails.

WIQD’s own documentation flags refresh-token CI support as not fully validated in some versions. Test your exact version, token issuance and Conditional Access on a test runner first. Do not disable MFA to make it work.

## Step 4: Create the pipeline

1. Go to **Pipelines > New pipeline**, choose **Azure Repos Git**, and select your repo.
2. Choose **Existing Azure Pipelines YAML file** and select `/azure-pipelines.yml` on `main`.
3. Select **Continue**, review the YAML, then **Save**. Don’t run it yet.
4. In the pipeline settings, confirm it points at the right repo and branch, and at the agent pool you chose.
5. Check that the YAML has two stages, **Discover** and **Release**, and that the Release job uses `environment: copilot-plugin-release` and the variable group from Step 3.

## Step 5: How packages are selected, validated and submitted

**Discover** decides which ZIPs this run releases and writes that list to a `selected.json` artifact.

- On a `main` run, it picks the ZIPs under `plugins/packages/` that changed. Compare against the commit of the **last successful release**, not just the previous commit; otherwise a push with several commits, or a run that failed, leaves packages behind.
- On a manual run, it picks every ZIP in the folder. Review the inventory before you approve one.
- On a pull request, it runs the checks but submits nothing.

For each selected ZIP, Discover logs the manifest ID, version and SHA-256. It should also fail the run if:

- the SHA-256 isn’t on the release owner’s approved list (stored where the pipeline can read it but developers can’t change it);
- the manifest ID doesn’t match the plugin’s existing catalog package;
- the version isn’t higher than the version already live or pending.

**Release** waits for approval, installs the pinned WIQD CLI, and handles each package on its own. It checks the ZIP hash again, then validates and submits:

```
wiqd plugin validate --mode package --package-file "./plugins/packages/HR-Helpdesk.zip" --json
wiqd plugin publish --package-file "./plugins/packages/HR-Helpdesk.zip" --json
```

Don’t combine `--package-file` with `--path`, `--manifest` or an explicit `--env`. Despite its name, `publish` here **submits a pending package**; it doesn’t approve it or make it available to users.

One failed plugin doesn’t stop the others; the batch is marked failed at the end. That makes reruns risky, so the pipeline must skip any package and version that is already pending or published before it submits again.

## Step 6: Run the first controlled test

Run the first release against a non-production tenant, or a tenant with a small approved test audience, using one known-good ZIP.

1. Commit the ZIP and select **Run pipeline** on `main`.
2. The first time the pipeline uses the protected environment and the variable group, Azure DevOps asks for permission. Select **View**, then **Permit**. Until someone does, the run looks stuck.
3. Review the Discover log and the `selected.json` artifact: only the intended ZIP should be there.
4. Approve the Release stage only after you compare the ZIP name, version and hash with the approved release record.
5. Watch the WIQD install, validation and submission steps.
6. Download the release-results artifact and open `release-results.json`.
7. In the Microsoft 365 admin center, confirm the pending catalog entry has the exact version you submitted.
8. Have the authorized administrator publish it under tenant policy, available to the test group only.
9. Sign in as a test user and confirm they can find and use the plugin, including its sign-in and connectors.

## Tracking every release

Each plugin gets its own record in `release-results.json`, so one failure never hides another plugin’s result.

| Field | Meaning |
| --- | --- |
| path | ZIP location in Git |
| pluginId | Manifest ID |
| version | Manifest version |
| sha256 | Exact ZIP fingerprint |
| sourceCommit | Git commit the release came from |
| validation | Passed or failed |
| submission | Submitted, awaiting admin approval; or failed or uncertain |
| recordedUtc | When the pipeline processed it |
| error | Failure details, when available |

This file is a **submission receipt**, not proof of publication. Close the loop with a step that queries the catalog (the read-only List and Get package calls are enough) and records approved, published and available. If a submission comes back uncertain, check the catalog before you retry; never rerun blindly.

Tag each released version in Git (for example `hr-helpdesk-v1.4.0`) and set artifact retention long enough for your audit requirements. Add failure notifications, so a broken release reaches someone before users notice it.

## Optional: publish with the Package Management API

The Agent 365 Package Management API can automate the admin’s last step, but treat it as an experiment for now. Its Publish operation is `POST https://graph.microsoft.com/beta/copilot/admin/catalog/packages/{id}/publish`, and it publishes a pending version together with its availability, a policy template and optional acquisition settings.

Three things to know before you build on it:

- It needs a Microsoft Agent 365 license and the `CopilotPackages.ReadWrite.All` permission, with admin consent.
- Publish and most write operations are beta or preview. Microsoft doesn’t support /beta APIs in production applications.
- It doesn’t upload ZIPs. WIQD submits the package; the API acts on the pending version that WIQD created.

To try it in a test tenant:

1. Submit a ZIP with WIQD and confirm a pending package exists.
2. Have the tenant admin confirm the API is enabled for the tenant.
3. Register a client in Microsoft Entra ID with only the permissions the operation needs, and have the admin grant consent.
4. Use List or Get package to find the package ID and its pending version.
5. Decide the policy template and the audience: STAGE packages to a test group, PROD packages org-wide.
6. Call Publish on a non-production package, then read the package back and check the admin center. An HTTP 200 doesn’t prove users can see it.

You don’t delete the old version before publishing. The pending version replaces the live one under the same package ID, keeping its settings and users. Deleting first would cause downtime and could lose the package’s availability and policy settings.

Don’t make this an automatic production stage until Microsoft supports the contract and your tenant owner signs off.

## Before production: rollback and a readiness checklist

Rollback has two speeds:

1. **Stop the damage now.** Block the package in the admin center, or with `POST /copilot/admin/catalog/packages/{id}/block`. Users lose access at once, and Unblock restores it.
2. **Restore the last good version.** Rebuild the previous tagged content with a **higher** version number, then release it through the pipeline as usual. Resubmitting the old ZIP unchanged will likely be rejected, because its version is lower than the one already live.

If a pending version should never go live, the API’s Reject operation declines a staged submission; it is a natural “no” path for your approval gate.

Work through this list before the first production release:

- Repo is private, and `main` requires PRs and release-owner review for `plugins/packages/`.
- Approval environment existed before the first run, with approvers and an exclusive lock.
- WIQD version is pinned and the agent pool meets the Node and PowerShell requirements.
- Refresh token is in Key Vault, with an owner and a renewal date.
- ZIP hashes are checked against the release owner’s approved list.
- Manifest ID and version are checked against the catalog before submission.
- Reruns skip packages that are already pending or published.
- Each release has a record, a Git tag and a verified catalog status.
- STAGE packages go to a test group only; PROD packages go org-wide.
- Rollback owner and steps are written down and tested once.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No ZIP selected | Is the file under `plugins/packages/` and committed? Was it a manual or a `main` run? |
| Run waits forever | The environment or variable group needs **Permit** on first use, or an approval is pending. |
| Manifest missing | Open the ZIP: `manifest.json` must sit at the root, not inside an extra folder. |
| Validation failed | Schema, package contents, app identity and target experience. |
| WIQD install fails | Node 24.15+, the exact version, npm access, runner logs. |
| Authentication fails | Tenant GUID, token expiry, consent, Conditional Access. Never print the token. |
| Submission uncertain | Don’t rerun. Check the catalog for the same package and version. |
| Two entries for one plugin | The manifest ID changed between releases, or an old manual copy is still there. |
| Submitted but invisible | Admin approval, availability audience, acquisition, host installation. |
| One package fails | Check that package in `release-results.json`; the others may already be submitted. |

## Wrapping up

The pipeline gives you repeatable submissions and a record for every plugin. Approval, audience and publication stay with the tenant admin, and that boundary is the point. Start with one plugin in a test tenant, close the production checklist, and add API-driven publishing only once Microsoft supports it.

## Sources

- [Plugin CI/CD](https://learn.microsoft.com/en-us/plugins/plugin-ci-cd)
- [WIQD installation](https://microsoft.github.io/wiqd/getting-started/installation/)
- [WIQD CI/CD authentication](https://microsoft.github.io/wiqd/getting-started/ci-cd-authentication/)
- [WIQD CLI reference](https://microsoft.github.io/wiqd/cli/reference/)
- [Package Management API overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/overview)
- [Azure Pipelines approvals and checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops)
