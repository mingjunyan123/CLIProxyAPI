# Fork differences vs upstream

## Claude native pass-through

Merge the following settings from config.example.yaml into existing deployments. The two adapter entrypoints and the compatibility floor are configured through upstream settings.

```yaml
upstream:
  claude:
    disable-claude-cloak-mode: true
    header-defaults:
      native-entrypoints: ["local-agent", "claude-desktop-3p"]
      min-native-version: "2.1.280"
```

Credential-specific cloak modes take precedence over the shared default. The template uses never to skip automatic first-party billing turn completion, diagnostics injection and extra first-party header completion. OAuth signing and credential identity processing still apply.

Standard Messages requests can qualify as native with a listed entrypoint, a matching Claude Code User-Agent, X-App set to cli or cli-bg, and the claude-code-20250219 beta. Missing or invalid metadata.user_id does not disqualify them. Measured helper profiles retain their own checks.

A nonblank inbound device_id string takes precedence over the credential pool. The account UUID comes from the OAuth credential and the session ID follows the request session. Disabled Claude OAuth credentials are blocked from outbound requests and token refresh.

## Claude OAuth outbound logging

`request-log` matches upstream. Inbound HTTP capture and the normal request log stay on that switch.

`observability.logs.claude-oauth-outbound-log: true` (legacy key `claude-oauth-outbound-log`)

- Independent of `request-log`.
- Writes Claude OAuth upstream request payloads as gzip.
- Default is `false` (`config.example.yaml`).

Files go under `logs/claude-oauth/<account>/` as gzip, named `{entrypoint}-YYYYMMDD-HHMMSS.ffffff.gz` (for example `cli-20260907-095330.425323.gz`). `less` can open them. API-key Claude traffic and non-Claude providers are not written there.

## Container image

`.github/workflows/ghcr-image.yml` publishes this fork's image:

- `ghcr.io/mingjunyan123/cliproxyapi:latest` and `:sha`
- `linux/amd64` only (no arm64 build)

Upstream does not ship this workflow or this image name.
