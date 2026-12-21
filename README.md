# Sharp Labs test agent keys

Public signing keys of the synthetic agents used in Sharp Labs' test environment.

- Test environment only: no real payments, no real customers.
- Public keys only. Nothing in this repository is a secret.
- The key set is served at `.well-known/http-message-signatures-directory`, in the HTTP Message Signatures directory format.
- The public key of the Lab's AP2 mandate issuer (`iss`: `https://sharp-labs.github.io/lab-agent-keys`) is served at `.well-known/mandate-issuer-jwks.json`, as a JWKS. It is a separate key from every agent's: agents cannot sign mandates under the issuer's name.
