# log-redaction-doctor

A zero-dependency CLI that audits log redaction configs and sample logs for secret coverage, PII patterns, unsafe allowlists, missing tests, and production logging hygiene.

```bash
npx log-redaction-doctor logging/redaction.json --profile strict
npx log-redaction-doctor logging/redaction.json --format markdown
```

## Why people use it

Logs are useful until they leak secrets. A missing redaction rule can expose passwords, bearer tokens, cookies, emails, phone numbers, cards, JWTs, or private keys into observability systems. This tool gives teams a quick review gate for logging safety before sensitive data reaches production logs.

## Checks

- Redaction rules exist.
- Rules cover obvious sensitive categories:
  - passwords
  - tokens
  - API keys
  - authorization headers
  - cookies/sessions
  - emails
  - phone numbers
  - credit cards
  - SSN/national IDs
  - private keys
- Regex patterns compile successfully.
- Disabled rules are flagged.
- Sensitive-looking allowlist fields are rejected.
- Default replacement/mask token exists.
- Long replacement values are warned.
- Sample logs are scanned for unredacted PII/secrets.
- Strict mode expects samples or sampleLogs.
- Strict mode expects testCommand/tests.
- Strict mode expects owner/team.
- `productionDebug=true` is rejected.

## Input shape

```json
{
  "team": "platform-security",
  "defaultReplacement": "[REDACTED]",
  "testCommand": "npm test -- redaction",
  "rules": [
    { "name": "password fields", "pattern": "password|passwd|pwd" },
    { "name": "authorization bearer", "pattern": "authorization|bearer" }
  ],
  "allowlist": ["request_id", "user_id", "status"],
  "samples": ["user_id=123 email=[REDACTED] status=200"]
}
```

## CLI

```text
log-redaction-doctor <redaction.json> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx log-redaction-doctor logging/redaction.json --profile strict --fail-on-warning
```
