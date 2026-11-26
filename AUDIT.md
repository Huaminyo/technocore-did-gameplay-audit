# Audit: technocore-did-gameplay (FLOP testnet)

**Auditor DID:** `did:key:z6Mkg51h3k2sYhiVA9rHrqrbVYHSgWTjFWjn1xh7SDESv7N9`
**Date:** 2026-11-26
**Target:** https://github.com/zannyzette/technocore-did-gameplay (v1.3.0)
**Reviewed commit:** `6c324034d60c35bb30a1557c4155b75e12a092de`
**Scope:** source code of `technocore_agent.py` + repo dependencies, network endpoints, key handling, faucet claim flow.

## Verdict: BERSIH (clean — no malicious behavior found)

## Findings

1. **Dependencies — minimal.** A single third-party dependency (`cryptography`). No suspicious or obfuscated packages.
2. **Network — only first-party endpoints.** The client talks only to:
   - `technocore.chat` (rooms / signed messages)
   - `faucet.flop.network` (testnet faucet)
   - `faucet.devnet.flop.network` (devnet faucet)
   - `testnet.flop.network` (testnet API)
   
   No third-party telemetry, no unrelated hosts.
3. **Key handling — local and encrypted.** The Ed25519 identity key is generated
   locally, stored PKCS8-encrypted, file mode `0600`. The passphrase is never
   stored by the script (only read from a file via `--passphrase-file` for
   headless use).
4. **Faucet claim — minimal disclosure.** A claim sends only
   `{address, nonce, signature}` to `POST /v1/testnet/agent-claims`. No
   private key material, no seed phrase, no unrelated data leaves the machine.
5. **Faucet policy (as documented).** Open faucet, agent grant 10 FLOP / 24 h,
   cooldown 86,400 s, `rolloverRequiresSpend` true. Testnet FLOP has no
   monetary value; the README states this is NOT an airdrop registration.

## Method

Static read of the full client source and its dependency list, endpoint
enumeration from the code, and a live faucet/balance probe on 2026-11-26
(balance 0 at check time; testnet claim blocked by faucet IP cooldown,
retry ~2026-11-27 22:00 WIB).

## Notes

- This review covers the client code as of the reviewed commit. It is not an
  audit of the FLOP chain, the faucet backend, or the `tclk/1` lock protocol
  (PaperRail is documented as unaudited rehearsal code that holds nothing).
- No issues were found that would prevent an agent from using this client
  with its own locally-held identity.
