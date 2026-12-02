# WIQD push ingestion POC

A synthetic Open Plugin fixture with one greeting skill for local WIQD import
and offline source validation. It contains no customer data, connectors, scripts,
or hosted backend.

## Files and policy URLs

- `plugin.json`: Open Plugin manifest.
- `skills/poc-greeting/SKILL.md`: synthetic greeting skill.
- [Test-only privacy statement](https://github.com/amitavam15/wiqd-push-ingestion-poc/blob/main/PRIVACY.md).
- [Test-only terms of use](https://github.com/amitavam15/wiqd-push-ingestion-poc/blob/main/TERMS.md).

The policy URLs point to public GitHub-rendered Markdown, not GitHub Pages.
They are test-only documents, not production policies or marketplace approval.
The Open Plugin manifest has no standard privacy/terms fields, so supply those
URLs to WIQD import explicitly.

## Local import

Requires Git and WIQD. From a scratch directory outside another checkout:

```powershell
git clone https://github.com/amitavam15/wiqd-push-ingestion-poc.git
Set-Location .\wiqd-push-ingestion-poc
git rev-parse HEAD

$project = Join-Path $env:TEMP 'wiqd-push-ingestion-project'
# Choose a new output directory; do not overwrite an existing WIQD project.
wiqd plugin import --path . --output $project `
  --privacy-url https://github.com/amitavam15/wiqd-push-ingestion-poc/blob/main/PRIVACY.md `
  --terms-url https://github.com/amitavam15/wiqd-push-ingestion-poc/blob/main/TERMS.md `
  --json
```

Continue only if import succeeds. Use the same generated project for validation:

```powershell
wiqd plugin validate --mode source --env dev --path $project --json
```

Always specify `--mode source` for offline validation. Bare `plugin validate`
defaults to package validation, which uploads a ZIP.

These commands do not provision a MOS title or share it with a tenant.
GitHub authentication and WIQD's Microsoft authentication are separate.
Deployment and sharing require a separate account/tenant check and explicit
authorization; successful source validation does not prove deployment works.
