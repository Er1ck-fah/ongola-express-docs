# 0004. Application-level encryption of personal data

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Senders register with their national identity card (CNI) number, and couriers' licences and CNI are kept with scans. A leaked database dump or backup must not expose them. Staff still need to find a sender by CNI number.

## Decision

- CNI numbers, document numbers and scans are encrypted by the API with **AES-256-GCM** before they reach the database or the file storage. The row's identity is part of the additional authenticated data, so a ciphertext copied to another row does not decrypt.
- Lookups go through a **blind index**: HMAC-SHA256 of the normalised value with a second, independent key.
- Both keys (`PII_ENCRYPTION_KEY`, `PII_HMAC_KEY`) come from the environment and are backed up outside the server. Viewing a scan is audited.

## Consequences

- A database dump or a stolen backup without the keys reveals no identity numbers.
- Losing the keys loses the data: key backup is part of the operations checklist.
- Only exact-match search is possible on encrypted fields; no partial or fuzzy search on CNI numbers.
- Key rotation is not implemented yet; it will need a re-encryption job.
