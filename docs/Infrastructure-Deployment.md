# ZeroTrace Infrastructure, Packaging & Deployment Architecture

- **Document Status:** Enterprise Design Baseline (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22

---

## 1. Deployment Topologies

| Topology | Target Audience | Stack | HA / SLA Target |
| --- | --- | --- | --- |
| **Enterprise Multi-AZ Kubernetes (Reference)** | Large self-hosted enterprises & SaaS cells | EKS/GKE/AKS/OpenShift + Helm + Terraform + managed or operator-run Kafka/Flink/ClickHouse/PG/Iceberg | Multi-AZ (`3` AZs), `99.95%` |
| **Dedicated Silo / Air-Gapped Cell** | Finance, defense, gov, healthcare | Offline Harbor/OCI mirror, signed Helm bundles, Redpanda/Kafka, MinIO (Object Lock), Vault KMS, offline license/rule sync | Multi-AZ or active-passive DC |
| **Single-Node / Lab (`Docker Compose`)** | PoCs, demos, rule authors, dev CI | Single-node Redpanda, ClickHouse, MinIO, PostgreSQL, Valkey, all ZeroTrace services | Dev/PoC only (no HA) |

---

## 2. Multi-AZ Reference Cloud Topology (`100,000` Endpoint Cell)

```mermaid
flowchart TB
    subgraph Internet["Corporate Fleets / Branch Offices"]
        AG["100k Endpoints<br/>(Linux / macOS / Windows)"]
        OP["SOC / Admins / IdP"]
    end

    subgraph VPC["Dedicated Regional VPC (3 Availability Zones)"]
        subgraph EdgeSub["Public / DMZ Subnets"]
            NLB["NLB / Envoy Gateway<br/>TLS 1.3 + mTLS (443)"]
            WAF["WAF + ALB<br/>Console & API (443)"]
        end

        subgraph AppSub["Private App Subnets (EKS / GKE / AKS)"]
            ING["zerotrace-ingest<br/>(12-40 pods, HPA)"]
            API["zerotrace-api<br/>(4-12 pods)"]
            FLT["zerotrace-fleet<br/>(3-6 pods)"]
            EXP["zerotrace-export<br/>(4-12 pods)"]
            FLK["Apache Flink Operator<br/>(16-32 TaskManagers)"]
        end

        subgraph DataSub["Isolated Data Subnets (No Egress)"]
            KFK["Kafka / Redpanda<br/>(6-9 brokers, NVMe, RF=3)"]
            CHK["ClickHouse Cluster<br/>(12 shards x 2 replicas)"]
            PGSQL["PostgreSQL 16 HA<br/>(1 primary + 2 sync/async)"]
            VKL["Valkey Cluster (3x2)"]
        end

        subgraph VaultSub["Isolated Evidence Account / VPC"]
            EVB["Evidence Vault Bucket<br/>(PrivateLink + CMK + Lock)"]
            KMS["KMS / HSM / Vault Transit"]
        end

        ICEB["Iceberg Lakehouse Bucket<br/>(S3 / GCS / Azure Blob + WORM)"]
    end

    AG -- "gRPC mTLS" --> NLB --> ING
    AG -. "Pre-signed PUT (VPCE)" .-> EVB
    OP -- "HTTPS + SSO" --> WAF --> API
    ING --> KFK --> FLK
    FLK --> CHK & ICEB & EXP & PGSQL
    API <--> PGSQL & CHK & VKL
    API -- "Break-Glass" --> EVB
    EVB <--> KMS
    FLT <--> PGSQL & VKL
```

---

## 3. Infrastructure Sizing Table (`100,000` Endpoints Reference Cell)

| Component | Baseline Count | Instance / Resource Spec | Storage | Autoscaling |
| --- | --- | --- | --- | --- |
| `zerotrace-ingest` | `12` pods (`40` peak) | `4 vCPU / 8 GB RAM` | Stateless | HPA on CPU (`65%`) & active gRPC streams |
| `zerotrace-api` | `4` pods (`12` peak) | `2 vCPU / 4 GB RAM` | Stateless | HPA on CPU & p99 latency |
| `zerotrace-fleet` | `3` pods | `2 vCPU / 4 GB RAM` | Stateless | Leader-elected HA |
| `zerotrace-export` | `4` pods (`12` peak) | `2 vCPU / 4 GB RAM` | Stateless | KEDA on Kafka consumer lag |
| `Kafka` (KRaft) | `6` brokers (`3` ctrl) | `16 vCPU / 64 GB RAM` | `10 TB` gp3/NVMe each (`60 TB` total) | Expand brokers + reassign partitions |
| `Apache Flink` | `2` JM + `16` TM (`32` peak) | TM: `8 vCPU / 32 GB RAM` | `500 GB` local NVMe (RocksDB) | Reactive mode / K8s operator |
| `ClickHouse` | `12` shards × `2` replicas | `16 vCPU / 64 GB RAM` | `8 TB` NVMe/node (`~192 TB` raw) | Add shard + distributed rebalance |
| `PostgreSQL 16` | `3` nodes (1P + 2R) | `8 vCPU / 32 GB RAM` | `1 TB` provisioned IOPS SSD | Vertical + read replicas |
| `Valkey` | `3` shards × `2` replicas | `4 vCPU / 16 GB RAM` | Persistent AOF snapshots | Shard expansion |
| `Iceberg / Evidence` | Object storage | Serverless managed | `~1 PB/yr` Iceberg; TTL-bounded Evidence | Elastic + lifecycle tiering |

*Network isolation:* Data subnets have zero direct internet access. Agent-to-Evidence uploads use VPC Endpoints / PrivateLink where applicable or dedicated presigned TLS 1.3 ingress endpoints.

---

## 4. Network Ports & Firewall Matrix

| Source | Destination | Port / Protocol | Purpose |
| --- | --- | --- | --- |
| Endpoints | `zerotrace-ingest` LB | `443/TCP` (gRPC/HTTP2 mTLS) | Telemetry, heartbeats, policy sync |
| Endpoints | Evidence Vault endpoint | `443/TCP` (HTTPS TLS 1.3) | Opt-in pre-signed encrypted evidence blobs |
| Operators / CI | `zerotrace-api` / UI | `443/TCP` (HTTPS TLS 1.3) | Console, REST API, SCIM, SSO callbacks |
| `zerotrace-export` | Customer SIEM / Webhooks | `443/TCP` or `6514/TCP` (TLS) | Alert/audit forwarding (egress allowlisted) |
| Internal services | Kafka / ClickHouse / PG / Valkey | `9093`, `9440`, `5432`, `6379` (mTLS/TLS) | Cluster-internal only (NetworkPolicy enforced) |

---

## 5. Endpoint Agent Fleet Packaging & Rollout

### 5.1 Native Packages
- **Linux:** Signed `.deb` (APT repo) and `.rpm` (YUM/DNF repo), static tarball for Alpine/air-gapped hosts, and signed **Helm DaemonSet** chart for Kubernetes nodes.
- **macOS:** Universal (`arm64`+`amd64`) signed & notarized `.pkg` with MDM configuration profiles (Jamf Pro, Kandji, Mosyle, Intune) pre-approving System Extension, Full Disk Access (PPPC), Network Extension, and optional TLS inspection CA.
- **Windows:** EV-signed & WHQL-certified `.msi` (`amd64` + `arm64`) supporting Intune, SCCM/MECM, and GPO silent install (`ENROLLMENT_TOKEN`, `INGEST_URL`, `RING=pilot`).

### 5.2 Automated Enrollment & mTLS PKI
1. Administrator creates a short-lived, scope-bound enrollment token (or enables cloud instance identity attestation: AWS IMDSv2/Nitro, GCP identity token, Azure MSI).
2. Agent generates a private key inside OS hardware keystore (TPM 2.0 / Secure Enclave / CNG), builds a CSR, and calls `POST /api/v1/agents/enroll` (or gRPC `Enroll`).
3. Internal CA (`cert-manager` / `step-ca` / Vault PKI) verifies attestation, issues a `7-day` X.509 leaf cert with `spiffe://zerotrace.<tenant_id>/agent/<agent_id>`, and marks the one-time token consumed.
4. Agent auto-renews at `50%` lifetime (`3.5 days`) with zero connection drop.

### 5.3 Air-Gapped Deployment Support
- Single offline bundle artifact (`zerotrace-airgap-<ver>.tar.zst`) containing OCI images, Helm charts, agent packages, initial signed DLP/rule bundle, and Cosign signature + SHA-256 manifest.
- Mirror script pushes images into Harbor/Artifactory/ECR Private; Helm values disable all external registries and telemetry URLs.

---

## 6. CI/CD, Release Engineering & Zero-Downtime Upgrades

```mermaid
flowchart LR
    PR["PR + Mandatory Review"] --> CI["Unit / Lint / SAST / Gitleaks /<br/>DLP Fuzz / Schema Compat"]
    CI --> BLD["Hermetic SLSA L3 Builders<br/>(Linux / macOS / Windows)"]
    BLD --> SGN["Sign: Cosign + EV/WHQL +<br/>Apple Notarize + SBOM"]
    SGN --> R0["Ring 0: Internal / Canary<br/>(24h soak)"]
    R0 --> R1["Ring 1: Pilot Fleet (10%)<br/>(48h soak)"]
    R1 --> R2["Ring 2: GA Wave Rollout<br/>(25%/hr + auto-rollback)"]
```

- **Backend Upgrades:** Rolling Kubernetes deployments with `PodDisruptionBudget`, backward-compatible expand-contract PostgreSQL migrations (`Atlas`/`Flyway`), Protobuf `BACKWARD_TRANSITIVE` compatibility checks in CI, and Flink savepoint-backed upgrades.
- **Agent Upgrades:** A/B atomic binary swap with automatic fallback if the new binary fails post-upgrade self-test or misses `3` consecutive heartbeats.
- **Terraform Modules:** Standardized `deploy/terraform/{aws,gcp,azure}` modules managing VPCs, KMS CMKs, Object Lock buckets, PrivateLink, IRSA/Workload Identity, and DB clusters with remote encrypted state.
