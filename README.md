# N8N v2 Queue Mode (Fixed)

[![Deploy on Zeabur](https://zeabur.com/button.svg)](https://zeabur.com/templates/XXXXX)

> Based on [N8N v2 with Worker & Task Runners](https://zeabur.com/templates/6LRV95) by SEAFOODHOLDHAND, with 12 critical fixes.

## Architecture

```
                    +---------------+
                    |  PostgreSQL   |  Data persistence
                    |    17         |
                    +-------+-------+
                            |
+-----------+    +----------+-----------+    +-----------+
|  Redis    |<---|      N8N (main)      |    |  runners  |
| 7-alpine  |    |  Web UI :5678        |    | JS/Python |
+-----+-----+    |  Task Broker :5679   |    | sandbox   |
      |          +----------------------+    +-----+-----+
      |                                            |
      |          +----------------------+          |
      +--------->|     worker           |<---------+
                 |  --concurrency=5     |  broker :5679
                 +----------------------+
```

- **N8N main** - Web UI + API + task broker
- **worker** - Executes workflows from Redis queue (concurrency=5)
- **runners** - Sandboxed JS/Python code execution (external mode)
- **Redis** - Bull queue for job scheduling
- **PostgreSQL** - All data storage (including binary data)

## Fixes (vs original 6LRV95)

| # | Fix | Why |
|---|-----|-----|
| 1 | Version pinned to **2.11.4** | `stable` tag causes main/worker/runner version mismatch |
| 2 | Shared secrets via template variables | Each service's `${PASSWORD}` is independently generated, causing encryption key desync |
| 3 | Volume path `/home/node/.n8n` | Official image user is `node`, home is `/home/node` not `/root` |
| 4 | `N8N_DEFAULT_BINARY_DATA_MODE=database` | Required for queue mode - binary data must be in DB for cross-worker sharing |
| 5 | `DB_POSTGRESDB_DATABASE=${POSTGRES_DATABASE}` | Correct Zeabur variable name (not `POSTGRES_DB`) |
| 6 | `N8N_NATIVE_PYTHON_RUNNER=true` | Enable native Python runner (n8n v2 removed Pyodide) |
| 7 | Worker `--concurrency=5` | Limit concurrency to prevent resource exhaustion |
| 8 | `GENERIC_TIMEZONE=Asia/Taipei` | Timezone configuration |
| 9 | No unnecessary `rm -f config` | Fresh deployments don't need config cleanup |
| 10 | Service dependencies | Ensures startup order: PostgreSQL/Redis -> N8N -> worker -> runners |
| 11 | Lowercase service names | worker/runners lowercase to avoid DNS hostname case issues |
| 12 | Custom `n8n-task-runners.json` | Override default runner config to unlock Python stdlib/external imports |

## Python Task Runner Config

The default `/etc/n8n-task-runners.json` in the runners image sets `N8N_RUNNERS_STDLIB_ALLOW` to empty string, overriding env vars and blocking all Python imports. This is a [known bug](https://github.com/n8n-io/n8n/issues/23175).

This template mounts a custom config via Zeabur's configs mechanism:

- Removes `-I` flag (isolated mode blocks PYTHONPATH)
- Adds `PYTHONPATH` for module resolution
- Sets `N8N_RUNNERS_STDLIB_ALLOW: "*"` to allow all stdlib imports
- Sets `N8N_RUNNERS_EXTERNAL_ALLOW: "*"` to allow all third-party imports

Reference: [n8n-TaskRunners-Starter](https://github.com/hahayo/n8n-TaskRunners-Starter)

### Installing third-party Python packages

The default runners image only includes stdlib. For packages like pandas/numpy:

1. Fork [n8n-TaskRunners-Starter](https://github.com/hahayo/n8n-TaskRunners-Starter)
2. Edit `task-runner/requirements.txt` to add your packages
3. Change the runners service in the template to `template: GIT` pointing to your repo

## Deploy

### Prerequisites

- [Zeabur CLI](https://zeabur.com/docs/deploy/cli) installed
- Logged in: `zeabur auth login`

### Command

```bash
# Generate secrets
ENC_KEY=$(openssl rand -hex 32)
AUTH_TOKEN=$(openssl rand -hex 32)

# Deploy (replace region and domain)
zeabur template deploy \
  -f template.yaml \
  --var PUBLIC_DOMAIN=<your-domain> \
  --var SHARED_N8N_ENCRYPTION_KEY=$ENC_KEY \
  --var SHARED_RUNNERS_AUTH_TOKEN=$AUTH_TOKEN \
  --region <your-region> \
  -i=false
```

### Template Variables

| Variable | Type | Description |
|----------|------|-------------|
| `PUBLIC_DOMAIN` | DOMAIN | Subdomain for n8n (e.g. `myapp` -> `myapp.zeabur.app`) |
| `SHARED_N8N_ENCRYPTION_KEY` | PASSWORD | Encryption key shared by all n8n services |
| `SHARED_RUNNERS_AUTH_TOKEN` | PASSWORD | Auth token shared by N8N/worker/runners |

## Verification

After deployment, verify in order:

### 1. Health Check

```bash
curl https://<domain>.zeabur.app/healthz
# Expected: 200 OK
```

### 2. Queue Mode

Create a Webhook -> Set workflow, confirm worker picks up tasks from Redis.

```bash
curl https://<domain>.zeabur.app/webhook/test-basic
# Expected: {"status":"queue_mode_works","timestamp":"..."}
```

### 3. Python Runner

Create a Webhook -> Code (pythonNative) workflow.

```bash
curl https://<domain>.zeabur.app/webhook/test-python
# Expected: {"python_works":true,"pi":3.14...,"factorial_10":3628800,...}
```

> Note: Code node language must be `pythonNative` (not `python`, which is deprecated Pyodide).

### 4. Concurrency

Send 5 concurrent requests, each sleeping 3 seconds. With `--concurrency=5`, total time should be ~4-5s not 15s.

```bash
time (for i in 1 2 3 4 5; do
  curl -s https://<domain>.zeabur.app/webhook/test-concurrency &
done; wait)
# Expected: real ~4-5s (parallel), not ~15s (serial)
```

## Known Limitations

- Port 5679 exposed externally - depends on Zeabur platform behavior, template cannot control
- No active health checks - startup order relies on dependency configuration
- Third-party Python packages require custom Docker image (see above)

## License

MIT
