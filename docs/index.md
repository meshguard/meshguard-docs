---
layout: home

hero:
  name: MeshGuard
  text: Neutral Control Plane for AI Agent Governance
  tagline: Microsoft Agent Governance Toolkit in your code. MeshGuard running your fleet.
  image:
    src: /logo.png
    alt: MeshGuard
  actions:
    - theme: brand
      text: Connect AGT
      link: /integrations/agt
    - theme: alt
      text: Architecture
      link: /concepts/agt-architecture

features:
  - icon: 🔐
    title: Neutral PDP
    details: Use AGT, LangChain, CrewAI, Bedrock, Vertex, OpenAI Agents, or custom PEPs against one managed policy decision plane.
  - icon: 📋
    title: Policy as Code
    details: Keep AGT-compatible YAML in Git, dry-run changes against historical decisions, then promote with review and rollback.
  - icon: 📊
    title: Tamper-Evident Audit
    details: Capture agent, operator, identity, and policy events in one exportable audit stream with cryptographic integrity.
  - icon: ⚡
    title: Fleet Operations
    details: Run sub-ms policy decisions, SIEM egress, SSO, SCIM, RBAC, alerting, and tenant isolation for production fleets.
  - icon: 🔗
    title: Portable Deployments
    details: Operate as managed SaaS, dedicated tenant, customer cloud, self-hosted Kubernetes, sovereign cloud, or air-gapped bundle.
  - icon: 🚨
    title: Regulated Ready
    details: Blueprinted paths for HIPAA, FedRAMP Moderate, SOC 2, PCI, FINRA, ISO 27001, and data residency reviews.
---

## Quick Install

```bash
pip install meshguard-agt
```

```python
from meshguard_agt import configure_agt_with_meshguard

kernel = configure_agt_with_meshguard(
    gateway_url="https://your-gateway.meshguard.app",
    tenant_id="acme-corp",
    agent_token="your-token",
    features=["policy", "audit", "identity", "trust", "mcp"],
)
```

## Why MeshGuard?

AGT is the right in-process governance kernel for many teams. MeshGuard is the neutral control plane that makes those governed agents operable across vendors, clouds, tenants, and regulated environments.

- One PDP RPC contract for AGT, LangChain, Bedrock, Vertex, OpenAI Agents, Claude, and custom agents.
- One operator console for policy lifecycle, SSO, SCIM, RBAC, audit query, alerting, SIEM egress, and tenant administration.
- One portable deployment model across MeshGuard SaaS, customer-owned cloud, sovereign regions, self-hosted Kubernetes, and air-gapped installs.
- One audit stream that customers can export, verify, and take with them.

MeshGuard does not compete with the agent framework. MeshGuard governs the fleet.

## Strategic Path

Start with [AGT integration](/integrations/agt), then move local YAML policies into [policy-as-code](/guide/migrating-from-agt-local). For architecture and PEP/PDP boundaries, see [AGT and MeshGuard architecture](/concepts/agt-architecture).

[Connect AGT →](/integrations/agt)
