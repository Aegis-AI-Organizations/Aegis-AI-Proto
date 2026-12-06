# Protobuf Ecosystem Architecture (v2)

`Aegis-AI-Proto` holds the protobuf contracts shared by the Gateway and the Brain, and uses `buf` to generate gRPC stubs. It is the source of truth for the **protobuf contracts**; other contracts (Temporal activities, HTTP and storage payloads, JSON) exist elsewhere.

## Version 2 (MVP)

Nine `.proto` files define **eight services**; `topology.proto` defines messages only.

| Service | Role |
| --- | --- |
| `ScanService` | Start and read scans, `WatchScanStatus`, `UpdateScanStatus`, reports, debug bundle and Crew report fields |
| `VulnerabilityService` | Findings with `source`, `proof_level` and, in current main, `remediation = 11`; evidences |
| `AgentService` | Registration, operational-secret verification, upload links, listing and status summary |
| `AuthService`, `InternalAuthService` | Login, invitation password setup, account and profile operations |
| `CompanyService` | Onboarding, deployment-token rotation and revocation, company update streams, audit reads |
| `BillingService` | Balance, ledger, adjustments, preflight and usage |
| `PingService` | Proves its own RPC path answers, not cluster health |

The topology messages describe hosts, containers, processes and ports. Message fields such as payloads, loot and timestamps do not establish cryptographically signed evidence.

## CI/CD code sync

`.github/workflows/proto-sync.yml` runs on pushes to `main` and `dev` (and on `workflow_call`). It generates Go and Python stubs, strips the `ValidateProtobufRuntimeVersion` call from the Python `_pb2.py` files (this does not guarantee universal compatibility) and pushes the generated code to the Gateway and Brain repositories.

- A generated-code push is not a deployment, and success depends on workflow execution and credential permissions.
- The workflow copies Go stubs into `internal/grpc/`, while the Gateway imports `internal/agrpc/aegis/v2`. Do not assume the sync updates the active client package.
- Current main sets `persist-credentials: false` on checkout so the token does not interfere with the cross-repository push.
