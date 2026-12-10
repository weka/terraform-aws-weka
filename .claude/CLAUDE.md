# terraform-aws-weka

AWS Terraform module for deploying and managing Weka distributed filesystem clusters on AWS.

## Agentic Flow

The main agent is an orchestrator. It should delegate work via Task tool and minimize direct tool use. Direct tool use is acceptable only for 1-2 quick checks to orient. Model should always be set explicitly on tasks/subagents.

### Delegation Model (in order)

1. **Haiku task** — all codebase exploration, investigation, searching, and reading files. Even for complex debugging — haiku can read and trace code paths. It's 10-20x cheaper than opus.
2. **Sonnet task** — code edits, test runs, build verification, deploy flows.
3. **Opus task** — only for complex plan generation that requires deep understanding of the codebase. Use it only while having better initial context from a haiku task, or when sonnet is struggling with execution.

## Rules

- On each code change, update `.claude/CLAUDE.md` and `README.md` if needed.
- Run `/simplify` on each code change.

## Project Structure

```
terraform-aws-weka/
├── main.tf                  # EC2 instances, ASGs, placement groups, launch templates
├── variables.tf             # 100+ input variables
├── outputs.tf               # Cluster access & helper commands
├── versions.tf              # Provider constraints (TF >=1.4.6, AWS >=6.0.0)
├── alb.tf                   # Application Load Balancer
├── lambdas.tf               # Lambda function resources
├── step_function.tf         # Step Function state machine
├── secrets.tf               # Secrets Manager resources
├── state.tf                 # DynamoDB state table
├── prerequisites.tf         # Network/IAM prerequisites
├── clients.tf               # Client node module invocation
├── data_services.tf         # Data services module invocation
├── protocol_gateways.tf     # Protocol gateway module invocation
├── user_data.sh             # EC2 user data script template
├── Taskfile.yml             # Build tasks (lambda zip, upload, hash)
│
├── modules/
│   ├── acm/                 # ACM certificates with Route53 DNS validation
│   ├── clients/             # Client EC2 instances (mount Weka FS, DPDK)
│   ├── data_services/       # Data services instances
│   ├── endpoint/            # VPC endpoints (EC2, Lambda, S3, DynamoDB, etc.)
│   ├── iam/                 # IAM roles, policies, instance profiles
│   ├── kms/                 # KMS key management for EBS encryption
│   ├── network/             # VPC, subnets, NAT, IGW, route tables
│   ├── protocol_gateways/   # NFS, SMB, S3 gateway instances (multi-NIC)
│   ├── security_group/      # Security group rules (SSH, HTTPS, Weka API)
│   └── self_signed_certificate/  # TLS cert generation for ACM
│
├── lambdas/                 # Go-based Lambda functions
│   ├── main.go              # Handler dispatcher
│   ├── go.mod               # Go 1.21.1
│   ├── functions/
│   │   ├── deploy/          # Installation scripts for new machines
│   │   ├── clusterize/      # Cluster initialization
│   │   ├── clusterize_finalization/  # Post-clusterization state update
│   │   ├── report/          # Deployment progress tracking
│   │   ├── status/          # Cluster health status
│   │   ├── fetch/           # Cluster/ASG info for state machine
│   │   └── terminate/       # Instance deactivation & termination
│   ├── common/              # Shared state/DynamoDB utilities
│   ├── connectors/          # AWS SDK session management
│   └── management/          # Cluster lifecycle logic
│
├── lambdas_distribution/    # Build scripts for Lambda packaging
├── examples/public_network/ # Example deployment configuration
├── release/                 # Release artifacts
├── supported_regions/       # Region support data
└── .github/workflows/       # CI: lambda build, terraform-docs, linting
```

## Key Technical Details

- **Instance types**: i3en and i8ge families (NVMe-optimized)
- **Min cluster size**: 6 nodes
- **Default instance**: i3en.2xlarge
- **Orchestration**: Lambda + Step Functions + CloudWatch (1-min interval)
- **State**: DynamoDB table
- **Secrets**: AWS Secrets Manager (admin password, weka.io token)
- **Providers**: AWS >=6.0.0, TLS >=4.0.0, Local >=2.0.0, Random >=3.5.0
- **Lambda language**: Go 1.21.1
- **Build**: Taskfile.yml (task v3+)
- **CI**: GitHub Actions (lambda build, terraform-docs, tf-style-checks)
- **Pre-commit**: terraform_fmt, terraform_tflint

### State locking

Cluster state lives in one DynamoDB item per state key (`Key`, `Value`, `Version`). Writes use
optimistic concurrency on the top-level numeric `Version` attribute through
`common.UpdateClusterState(ctx, table, hashKey, stateKey, mutate)` (`lambdas/common/common.go`): consistent
read, `mutate`, conditional `UpdateItem` (`attribute_not_exists(Version) OR Version = old`), and on
conflict a jittered 50-500ms backoff and retry until a 15s budget runs out (capped at the Lambda ctx
deadline minus 2s). A missing `Version` counts as 0. Never write `Value` without going through this helper. There is no `Locked` mutex any more; the leftover `Locked` attribute
on old deployments (and in `state.tf`) is ignored. Reads use `common.GetClusterState` (no lock needed).

### IAM conventions

- Instance roles attach the AWS managed policy `arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore`.
  Do **not** reintroduce `AmazonEC2RoleforSSM`: it is deprecated and grants S3 read/write on `Resource: "*"`.
- Most attachments use `aws_iam_policy_attachment`, which is *exclusive* (it detaches principals it does
  not track). This is deliberate for now: the policies it attaches are module-created and uniquely named,
  so the practical risk is low, and converting them forces a disruptive one-time upgrade on every existing
  deployment. Prefer `aws_iam_role_policy_attachment` for any **new** attachment. See
  `IAM-MIGRATION-FINDINGS.md` before proposing a bulk conversion.
- Instance-side permissions come from scoped inline policies (`modules/*/iam.tf`, `modules/iam/ec2.tf`):
  S3 tiering is limited to the cluster's own OBS bucket, and CloudWatch Logs to `/wekaio/<name>*`.
  The CloudWatch agent ships logs only (no `metrics` block), so `cloudwatch:PutMetricData` is not needed.

### Capacity reservations

Every node type takes either `capacity_reservation_id` (one ODCR) or
`capacity_reservation_resource_group_arn` (a pool of several), never both — a `lifecycle`
precondition on each launch template enforces this. A launch template's
`capacity_reservation_target` only accepts one ID *or* one resource group ARN, so a pool is
the only way to target several reservations; the module never creates or mutates the pool.

The pool path also sets `capacity_reservation_preference = "capacity-reservations-only"`.
This is deliberate, not incidental: targeting a single ID already fails the launch when
capacity runs out, but targeting a pool silently falls back to paid On-Demand unless the
preference is pinned. The single-ID path must keep emitting **no** preference, so that an
existing `capacity_reservation_id` deployment produces a byte-identical launch template and
does not trigger instance replacement.

### User data hooks

Backends take `custom_data` (appended to `user_data.sh`); clients take `clients_custom_data_pre_mount` /
`_post_mount`; data services take `data_services_custom_data_pre_deploy` / `_post_deploy`, injected into
`modules/data_services/init.sh` inside `%{ if ... ~}` directives so that leaving them empty renders byte-identical
user data (no launch template diff on upgrade). Keep that property when adding hooks elsewhere (protocol gateways
still have none).

## Key Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `get_weka_io_token` | required | Token to download Weka releases |
| `cluster_name` | "poc" | Cluster identifier |
| `cluster_size` | 6 | Number of backend nodes |
| `instance_type` | "i3en.2xlarge" | EC2 instance type |
| `weka_version` | "" | Weka release version |
| `prefix` | "weka" | Resource name prefix |
| `create_alb` | true | Create Application Load Balancer |
| `tiering_enable_obs_integration` | false | Enable S3 object store tiering |
| `capacity_reservation_resource_group_arn` | null | ODCR pool to launch backends into (see above) |

## Key Outputs

- `cluster_helper_commands` — map with `get_ips`, `get_password`, `get_status` CLI commands
- `alb_dns_name` — ALB DNS for cluster access
- `pre_terraform_destroy_command` — must run before `terraform destroy`
