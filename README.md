# neralake/.github

Centralized GitHub Actions workflows and actions for the neralake organization. Member repositories call these with a small triggering workflow — the logic lives here.

---

## Reusable Workflows

### `shortcut-check` — Enforce Shortcut Ticket

Blocks a PR from merging unless a valid Shortcut ticket ID is found in the branch name, PR title, or PR body. Accepted formats: `123/feature-name`, `sc-123`, `ch-123`, `story/123`, `epic/123`.

**Requires:** `SHORTCUT_API_TOKEN` org secret.

```yaml
# .github/workflows/compliance.yml
name: Compliance Checks
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  shortcut-check:
    uses: neralake/.github/.github/workflows/shortcut-check.yml@main
    secrets: inherit
```

---

## Reusable Actions

### `contract-codegen-check` — Contract Codegen Is Current

Regenerates a consumer's contract code from `buf.build/neralake/contracts` and fails if the
result differs from what is committed. Catches stale generated code and generated code that
was hand-edited instead of changing the proto.

**Requires:** `BUF_TOKEN` (a BSR token with read access to the org). Composite actions cannot
read secrets, so it must be passed in. The calling job must already have run `setup-node` and
installed dependencies — this action does neither.

```yaml
- uses: neralake/.github/actions/contract-codegen-check@main
  with:
    gen-dir: src/gen          # functions/shared/gen in serverless
    buf-token: ${{ secrets.BUF_TOKEN }}
```

The module reference in each consumer's `buf.gen.yaml` is unpinned, so this compares against
whatever the BSR holds *now*. A red result is therefore not always the PR author's fault — it
also fires when someone else publishes a contract change. The failure message says so; keep
that wording if you edit it, or the check gets written off as flaky.

### `gql-schemas-codegen-freshness-check` — GraphQL Types Are Current

Regenerates a frontend's GraphQL types from the `@neralake/schema-*` packages pinned in its
`package.json` and fails if the result differs from what is committed. Catches stale types,
types generated against a running backend with a `:local` script, and hand-edited output.

**Requires:** nothing of its own. The calling job must already have run `setup-node` and
installed dependencies — this action does neither — and the workflow needs
`CLASSIC_GITHUB_TOKEN` in `env` for `npm ci` to reach the private packages.

```yaml
- name: Check generated types are up to date
  uses: neralake/.github/actions/gql-schemas-codegen-freshness-check@main
  with:
    gen-dir: src/generated     # src/types/gql in customer-portal
```

**Inputs:**

| Input | Default | Description |
|---|---|---|
| `gen-dir` | _(required)_ | Directory holding the generated types |
| `generate-script` | `generate` | npm script that regenerates them |

This proves committed operations are a subset of the pinned schema. The version gate proves
the pinned schema is a subset of the deployed one. Neither alone proves a shipped query can
be answered — keep both.

It assumes codegen writes prettier-clean output, which both frontends get from
`hooks.afterAllFileWrite: ['npm run format']` in their codegen config. A consumer without
that hook would see formatting noise in the diff.

---

### `gql-schema-pins-deployed-check` — Pinned Schema Is Deployed

Fails if a frontend pins a `@neralake/schema-*` version ahead of the version dist-tagged for
the environment it is going to, i.e. it would query fields that environment does not serve.
The backends' `make deploy` moves the `staging` and `production` tags.

**Requires:** Node set up by the calling job, and `CLASSIC_GITHUB_TOKEN` in `env`. No `npm ci`.

```yaml
- uses: neralake/.github/actions/gql-schema-pins-deployed-check@main
  with:
    environment: staging    # production when promoting
```

If the backend hasn't reached that environment yet, re-run the job once it has.

**Locally**, each frontend's `make check-schema-pins` runs a copy of the same lines. Change
both together:

```sh
make check-schema-pins ENV=production      # customer-portal
make check-schema-pins STAGE=production    # admin-portal
```

---

### `publish-graphql-manifests` — Publish Operation Manifests

Uploads a frontend's persisted-operation manifests to its environment's manifest bucket, where
the backends' contract gate reads them. Owns the bucket name and key layout
(`neralake-graphql-manifests-<environment>` / `manifests/<app>/<graph>.json`) so deploy
workflows do not repeat it.

**Requires:** AWS credentials for the target environment, already configured by the calling job
— both frontend deploys do this before they deploy. Run it **after** the deploy succeeds: a
manifest naming operations the live frontend never received would let the gate clear a field
removal that breaks that environment.

```yaml
- name: Publish operation manifests
  uses: neralake/.github/actions/publish-graphql-manifests@main
  with:
    app: admin-portal
    gen-dir: src/generated          # src/types/gql in customer-portal
    environment: ${{ needs.determine-environment.outputs.environment }}
```

**Inputs:**

| Input | Default | Description |
|---|---|---|
| `app` | _(required)_ | Frontend publishing the manifests; becomes the key prefix |
| `gen-dir` | _(required)_ | Directory holding the generated output, one subdirectory per graph |
| `environment` | _(required)_ | `staging` or `production`; selects the bucket |
| `graphs` | `strategicplan user` | Space-separated graphs to publish |

Every manifest is checked to exist before any is uploaded. The gate reads each graph
independently, so a half-published set would have it comparing a new manifest against a stale
one.

---

### `graphql-contract-gate` — Backend Schema Keeps Live Frontends Working

Fails a backend change whose GraphQL schema would reject an operation a **deployed** frontend
still sends. It fetches the operation manifests both frontends publish on deploy
(`publish-graphql-manifests`), from staging and production, and runs
`graphql-inspector validate` on every operation: customer-portal's against the customer schema,
admin-portal's against the admin schema.

**Requires:** Node, set up by the calling job. Read-only manifest credentials for both
environments (`s3:GetObject` on `manifests/*`). Each bucket is readable only from its own
account, so the action takes both credential sets as inputs.

```yaml
- name: Check live frontends still validate
  uses: neralake/.github/actions/graphql-contract-gate@main
  with:
    graph: user                               # strategicplan in that repo
    skip-if-unchanged-against: ${{ github.base_ref }}
    staging-aws-access-key-id: ${{ secrets.CONTRACT_GATE_STAGING_AWS_ACCESS_KEY_ID }}
    staging-aws-secret-access-key: ${{ secrets.CONTRACT_GATE_STAGING_AWS_SECRET_ACCESS_KEY }}
    production-aws-access-key-id: ${{ secrets.CONTRACT_GATE_PRODUCTION_AWS_ACCESS_KEY_ID }}
    production-aws-secret-access-key: ${{ secrets.CONTRACT_GATE_PRODUCTION_AWS_SECRET_ACCESS_KEY }}
```

**Inputs:**

| Input | Default | Description |
|---|---|---|
| `graph` | _(required)_ | `user` or `strategicplan`; selects the manifests |
| `customer-schema` | `src/application/customer/customer.schema.gql` | SDL customer-portal generates against |
| `admin-schema` | `src/application/admin/admin.schema.gql` | SDL admin-portal generates against |
| `staging-aws-*`, `production-aws-*` | _(none)_ | Read-only manifest credentials, per environment |
| `aws-region` | `ca-central-1` | Region of the manifest buckets |
| `skip-if-unchanged-against` | _(empty)_ | Base branch; pass without fetching if neither schema differs from it |

It **fails closed**: missing credentials, a missing manifest, or an empty one fail the gate
rather than shrinking what it checks. It stops at the first frontend that breaks. Deprecated
usage is listed but passes, because deprecating is the expand step. The list shows what still
blocks the contract step.

Leave `skip-if-unchanged-against` empty in deploy workflows. Before a deploy the question is
whether *this* schema works with what is live now, whatever the PR saw.

It proves operations are still accepted, not that responses keep their shape. A non-null field
turning nullable validates fine. The backends' `schema:check` forces a breaking bump for that.

**Locally**, from a backend checkout, with that environment's credentials active:

```sh
aws s3 cp s3://neralake-graphql-manifests-staging/manifests/customer-portal/user.json - \
  | jq -r '.[]' > /tmp/operations.graphql
npx @graphql-inspector/cli validate /tmp/operations.graphql \
  src/application/customer/customer.schema.gql --noStrictFragments
```

---

### `trivy-scan` — Security Scanning

Runs two Trivy filesystem scans in sequence: one for exposed secrets, one for vulnerabilities. Results are printed as a table in the job log.

```yaml
# .github/workflows/security-scan.yml
name: Security Scan
on:
  pull_request:
    branches:
      - main
  push:
    branches-ignore:
      - main

jobs:
  trivy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: neralake/.github/actions/trivy-scan@main
```

**Inputs** (all optional — defaults shown):

| Input | Default | Description |
|---|---|---|
| `severity` | `CRITICAL,HIGH` | Severities to report for the vulnerability scan |
| `exit-code` | `0` | `0` = advisory only; `1` = fail the job on findings |
| `ignore-unfixed` | `true` | Skip vulnerabilities with no available fix |
| `scan-ref` | `.` | Path to scan for secrets (and vulnerabilities if `vuln-scan-ref` is not set) |
| `vuln-scan-ref` | _(scan-ref)_ | Override the path for the vulnerability scan only |

**Example with stricter enforcement:**

```yaml
    steps:
      - uses: actions/checkout@v6
      - uses: neralake/.github/actions/trivy-scan@main
        with:
          exit-code: 1
          severity: 'CRITICAL,HIGH,MEDIUM'
```

---

### `codeql-scan` — SAST Security Analysis

Runs CodeQL static analysis using the `security-extended` query suite, tuned for JavaScript/TypeScript back-end services (NestJS, Express, GraphQL). Catches logic-level vulnerabilities that dependency scanners miss: SQL/NoSQL injection, path traversal, SSRF, prototype pollution, ReDoS, and more.

Findings are surfaced as **PR annotations** (visible in the Files Changed tab) and a **job summary table** — no GitHub Advanced Security subscription required.

```yaml
# .github/workflows/security-scan.yml
name: Security Scan
on:
  pull_request:
    branches:
      - main
  push:
    branches-ignore:
      - main

jobs:
  codeql:
    runs-on: ubuntu-latest
    permissions:
      security-events: write  # required for CodeQL database upload
    steps:
      - uses: actions/checkout@v6
      - uses: neralake/.github/actions/codeql-scan@main
```

**Inputs** (all optional — defaults shown):

| Input | Default | Description |
|---|---|---|
| `exit-code` | `0` | `0` = advisory only; `1` = fail the job on high/critical findings |

**Example with stricter enforcement:**

```yaml
    steps:
      - uses: actions/checkout@v6
      - uses: neralake/.github/actions/codeql-scan@main
        with:
          exit-code: '1'
```
