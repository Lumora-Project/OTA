# Lumora OTA

Signed maintainer records and OTA metadata for Lumora.

```
keys/lumora_cert_public.pem     public certification key (also in Settings)
maintainers/<name>.json(.sig)   one record per certified maintainer
revoked.json(.sig)              revoked maintainer numbers
devices/<codename>.json         OTA update feed per device (Updater)
tools/lumora-cert               owner tool: init, fingerprint, issue, revoke, verify
```

## How a build becomes official

1. The maintainer applies in
   [apply_maintainer](https://github.com/Lumora-Project/apply_maintainer) and,
   once accepted, sends their `platform.x509.pem`. Never the `.pk8`.
2. The owner signs their record:

   ```
   tools/lumora-cert issue --maintainer FebriCahyaa --number LMR-0001 \
       --device lavender='Redmi Note 7' --platform-cert platform.x509.pem
   tools/lumora-cert verify
   ```

3. The maintainer sets `LUMORA_MAINTAINER := FebriCahyaa` in their device
   tree and signs the ROM with the same platform key. The build copies the
   record to `/product/etc/lumora/`; Settings checks it offline.

A record states: number, maintainer name, devices, SHA-256 of the
maintainer's platform certificate (more than one while rotating keys) and
whether it is active.

| Settings shows | When |
|---|---|
| Official | record valid and active, device listed, ROM signed with a listed key, same maintainer name |
| Community | anything else; the maintainer name from the device tree is still shown |
| Unknown | the record was altered, or the build claims OFFICIAL and fails |

Builds of a certified device tree made by others with their own keys are
community builds: the name alone never makes a build official.

## Rules

* The certification key is created encrypted (`lumora-cert init`, AES-256,
  passphrase) and used only on the owner's machine. Keep an offline backup.
* Records signed with AOSP test keys are refused.
* `lumora-cert verify` must pass before every push.
* To stop certifying a maintainer: `issue ... --inactive`, or
  `lumora-cert revoke LMR-0001` (checked online when a user taps
  "Check again").

Signatures: ECDSA P-256 over SHA-256 of the file bytes
(`openssl dgst -sha256 -sign`).
