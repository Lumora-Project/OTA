# Lumora OTA

Signed maintainer records and OTA data for Lumora.

## Structure

| Path | Content |
|---|---|
| `keys/lumora_cert_public.pem` | Certification public key |
| `maintainers/<name>.json` + `.sig` | Certified maintainers |
| `revoked.json` + `.sig` | Revoked certificates |
| `devices/<codename>.json` | OTA update feed |
| `tools/lumora-cert` | Certification tool (owner only) |

## Certify a maintainer

```
tools/lumora-cert issue --maintainer NAME --number LMR-0001 \
    --device codename="Model" --platform-cert platform.x509.pem
tools/lumora-cert verify
```

## Rules

- Only `platform.x509.pem` is accepted, never a private key.
- AOSP test keys are refused.
- Run `tools/lumora-cert verify` before every push.
