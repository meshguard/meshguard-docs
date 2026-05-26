# AGT Response Decision Record

This record resolves the PRD open decisions for immediate execution.

| ID | Decision | Resolution |
|---|---|---|
| OD-1 | OSS posture for control-plane core | Extract policy evaluation into `meshguard-engine` under Apache 2.0. Keep multi-tenant orchestration, storage, identity, audit storage, billing, and console proprietary. |
| OD-2 | Adopt SPIFFE for agent identity | Adopt SPIFFE/SPIRE as first-class mode alongside JWT. JWT remains default for compatibility. |
| OD-3 | Hosted free tier for AGT integration | Ship a free tier for AGT policy and audit. Fleet ops, RBAC, SSO, retention, SIEM, federation, and dedicated deployments are paid. |
| OD-4 | Cedar and Rego policy languages | Support Cedar and Rego as migration inputs. AGT-compatible YAML remains the recommended native format. |
| OD-5 | Trillian vs in-house Merkle structure | Use Trillian for Merkle tree structure where deployable. Keep ingestion, batching, retention, witness anchoring, and export workflows in MeshGuard. |

## Immediate Scope

- Make AGT the canonical in-process PEP story.
- Publish the stable PDP contract and HTTP fallback.
- Put public SDKs into maintenance mode with migration paths.
- Prioritize control-plane hardening, audit integrity, identity, policy-as-code, and operator console work over standalone SDK feature growth.

