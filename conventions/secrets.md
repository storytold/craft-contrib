# Secrets

Give every user-facing credential a stable prefix that names the issuing system and purpose. For example, `artcraft_api_` identifies an ArtCraft API key and `render_hook_` identifies a render webhook secret. A recognizable prefix helps support route a report and gives secret scanners a pattern to redact.

**For API callers:** Treat the entire token as an opaque, case-sensitive string. Its prefix and length may change. Send it exactly as issued and use the documented credential field or authentication scheme to choose how to send it.

## Issuing and handling credentials

- Generate the secret body with a cryptographically secure random generator. ArtCraft API keys use 40 random lowercase Crockford Base32 characters after the prefix. Keep bare UUIDs out of credential formats. [ArtCraft key generator](https://github.com/storytold/artcraft-services/blob/main/crates/service/web/storyteller_web/src/util/generate_api_key.rs)
- Show a new API key once. For a bearer key used only to verify incoming requests, store a digest and compare it in constant time. For a secret the service must retrieve, such as a webhook signing key, use the service's secret store.
- Give the credential record its own public ID for listings, logs and revocation. Redact the credential itself from logs, traces and error messages.
- Support rotation and revocation. If a key leaks, revoke it and issue a replacement. Use explicitly incomplete examples such as `artcraft_api_<redacted>` in docs and tickets.

A resource ID can appear in a URL. Possession of a bearer key grants access, so callers should transmit it in the authorization header over HTTPS. See [Craft IDs](craft_id.md) and the [OWASP secrets management guide](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).
