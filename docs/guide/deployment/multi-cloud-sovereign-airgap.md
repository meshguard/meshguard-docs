# Multi-Cloud, Sovereign, And Air-Gapped Deployment

MeshGuard is one product across deployment modes. Feature differences should come from policy and operational constraints, not separate SKUs.

| Mode | Substrate | Notes |
|---|---|---|
| Managed SaaS US | AWS US regions | Default deployment. |
| Managed SaaS EU | AWS EU or Azure West Europe | EU data residency. |
| Managed SaaS UK | AWS eu-west-2 | UK data residency. |
| Dedicated tenant | Single-tenant MeshGuard cloud | Isolation for mid-enterprise. |
| Customer cloud operated by MeshGuard | Customer AWS, Azure, GCP, OCI | Enterprise procurement and residency. |
| Customer-operated cloud | Customer account | Regulated and sovereign operations. |
| On-prem Kubernetes | Customer cluster | Sovereign and disconnected-preferred environments. |
| Air-gapped | Offline bundle | Defense and disconnected environments. |

## Required Artifacts

- Single Helm chart with values profiles.
- Terraform modules for AWS, Azure, GCP, and OCI.
- Signed OCI image bundle.
- Offline license activation.
- Offline audit anchor verification.
- Customer-managed key integration.
- Region-pinning policy checks.

## Acceptance Target

An air-gapped install must complete from offline media in 60 minutes or less including data initialization.

