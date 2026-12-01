# Backend on AWS Lightsail: plan and playbook

- Status: plan. Nothing in this document has been created on AWS yet.
- Facts verified on 2026-12-01 against the pages listed in [Sources](#sources). Prices, free-tier offers and limits change; check them again before creating resources.
- Scope: the backend (Django API, Celery worker, PostgreSQL, Redis). The frontend stays on Vercel and product images stay in the S3 bucket `portfolio-bucket-franco` (`us-east-1`), in the same AWS account as the instance.
- History: this file replaces the earlier playbook (Caddy and a static IP on a Compute Engine VM, in git history) and the plan for a free `e2-micro` on Google Cloud of 2026-11-30, which was never committed. [Section 16](#16-alternatives-considered) says what was kept from it.

Commands are written for AWS CLI v2 and Docker Compose v2. Check flags with `--help` before running them. Steps marked `[Owner]` are for the account holder, in a console or with admin credentials. The rest run on the instance over SSH.

---

## 1. Goal and constraints

Goal: run the Urban Attic backend 24/7 for the portfolio demo, at a fixed low monthly cost, on one Lightsail instance with every service in Docker Compose.

Constraints:

- One Linux/Unix Lightsail instance on the $7 bundle: 1 GB of RAM, 2 burstable vCPUs, a 40 GB SSD, 2 TB of data transfer and a public IPv4 address.
- Region `us-east-1` (N. Virginia), where the media bucket is.
- The API needs a public HTTPS hostname under `francocazal.com` (DNS on Cloudflare), because the Vercel rewrite and the Stripe webhook call it.
- Secrets stay on the instance, outside git.
- No managed database or cache. A Lightsail managed database costs more than the instance (from $15 a month, to check), and the demo data fits in a container.
- Traffic is demo traffic: a few visitors at a time and Stripe test-mode payments.

## 2. Current state

| Component | Where it is today |
|---|---|
| Frontend | Vercel, `urbanattic.vercel.app`. [`frontend/vercel.json`](../frontend/vercel.json) rewrites `/api/*` to `https://urbanattic-api.francocazal.com/api/*` (changed on 2026-12-01 from `api.urbanattic.francocazal.com`, see [section 6](#6-https-and-the-public-hostname)). Neither hostname has a DNS record yet, so `https://urbanattic.vercel.app/api/v1/health/` returns 502. `urbanattic.francocazal.com` has no DNS record either. |
| Backend | Previously Railway (`urbanattic.up.railway.app`), which no longer answers (checked 2026-11-30). The README marks the live demo as offline. |
| Production files | [`docker-compose.prod.yml`](../docker-compose.prod.yml) (postgres, redis, backend with Gunicorn, celery, caddy), [`compose.lightsail.yml`](compose.lightsail.yml) (the 1 GB tuning and the tunnel, [section 10](#10-compose-override)), [`Caddyfile`](Caddyfile) (fallback only), [`backend/.env.production.example`](../backend/.env.production.example). |
| Image | Compose builds [`backend/Dockerfile`](../backend/Dockerfile), which runs `collectstatic` at build time with a dummy `SECRET_KEY`. Whitenoise serves the static files from the image. `backend/Dockerfile.prod` and `backend/Procfile` date from the Railway setup and compose does not use them. |
| Media | AWS S3 through django-storages ([`production.py`](../backend/config/settings/production.py), `AWS_S3_CUSTOM_DOMAIN`). The seeded images are in the bucket and are public-read. Browsers load them from `<bucket>.s3.amazonaws.com`, so image bytes never pass through the instance. |
| Email | SendGrid through the django-anymail HTTP API. Celery sends three tasks: order confirmation, email verification and password reset. |
| DNS | `francocazal.com` is on Cloudflare nameservers (full setup). |

## 3. Lightsail facts (verified 2026-12-01)

| Item | What the official page says | Source |
|---|---|---|
| $7 bundle | Linux/Unix, public IPv4: 1 GB memory, 2 vCPUs, 40 GB SSD, 2 TB transfer. Billed by the hour, up to the monthly price. | [Pricing](https://aws.amazon.com/lightsail/pricing/) |
| Data transfer | Inbound and outbound both count toward the allowance. Only outbound transfer past the allowance is charged. Plans in São Paulo and some Asia Pacific regions get half the allowance. | [Pricing](https://aws.amazon.com/lightsail/pricing/) |
| CPU | Burstable. The $7 plan has a 10% baseline. Every plan accrues 4.17% of burst capacity per hour, up to what it can earn in 24 hours, and spends it whenever CPU use is above zero. | [Baseline and burst](https://docs.aws.amazon.com/lightsail/latest/userguide/baseline-cpu-performance.html), [Identify bursting](https://docs.aws.amazon.com/lightsail/latest/userguide/identifying-instance-burst.html), [Accrual](https://docs.aws.amazon.com/lightsail/latest/userguide/cpu-burst-capacity-accrual.html) |
| Public IP | The default public IPv4 address changes every time the instance stops and starts. A static IP is free while attached to an instance and is charged while it is not ($0.005 an hour after the first hour, per re:Post answers). | [Static IP](https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-static-ip-addresses-in-amazon-lightsail.html), [Create a static IP](https://docs.aws.amazon.com/lightsail/latest/userguide/lightsail-create-static-ip.html) |
| Snapshots | Manual and automatic instance snapshots cost $0.05 per GB-month. | [Pricing](https://aws.amazon.com/lightsail/pricing/) |
| Firewall | Separate IPv4 and IPv6 firewalls, inbound rules only. A rule can allow the `lightsail-connect` alias, the addresses of the console's browser SSH client. `PutInstancePublicPorts` closes every port not included in the request. | [Firewalls](https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-firewall-and-port-mappings-in-amazon-lightsail.html), [PutInstancePublicPorts](https://docs.aws.amazon.com/lightsail/2016-11-28/api-reference/API_PutInstancePublicPorts.html), [PortInfo](https://docs.aws.amazon.com/lightsail/2016-11-28/api-reference/API_PortInfo.html) |
| Alarms | Up to two alarms per metric, free. Notifications by console banner, email or SMS; the contacts are set per region. | [Disk alarms](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-configure-disk-performance-alarms.html), [Status check alarms](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-configure-status-check-alarms.html), [Notifications](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-notifications) |
| Free offers | Lightsail is part of the AWS Free Tier. A 3-month trial (750 hours a month on one eligible bundle per account) applies to accounts that start using Lightsail on or after 2021-07-08, per re:Post. Accounts created on or after 2025-07-15 get the credit-based Free plan instead (up to $200, for 6 months). Which offer this account has, and whether the $7 bundle is eligible, is to check in the console when creating the instance and in Billing, Free Tier. | [Pricing](https://aws.amazon.com/lightsail/pricing/), [re:Post](https://repost.aws/questions/QUpFavvwiBQ7qouYP9EqVTUw/how-does-exactly-3-months-trial-of-lightsail-work), [Free Tier update](https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan) |
| Budgets | Budgets without actions are free, with no limit on how many. They only alert and do not stop spending. | [Budgets FAQ](https://aws.amazon.com/aws-cost-management/aws-budgets/faqs/) |
| Cloudflare Tunnel | "Available on all plans." `cloudflared` opens outbound connections and needs no inbound ports. | [Tunnel docs](https://developers.cloudflare.com/tunnel/), [Cloudflare blog](https://blog.cloudflare.com/tunnel-for-everyone) |
| Cloudflare certificates | Universal SSL covers the apex and first-level subdomains only. Deeper subdomains "will not serve a valid certificate". | [Universal SSL limitations](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/) |

## 4. Does it fit in 1 GB?

Yes, for a demo with light traffic and with the settings below. The stack runs with roughly 140–400 MB of headroom, and swap is only a safety net. There is no room for Flower, a monitoring agent, or more than one or two Gunicorn processes.

### Memory budget

The figures are estimates for this stack, not measurements. Measure them after 24 hours with `free -m` and `docker stats --no-stream` (to check). Expect `MemTotal` around 950–980 MiB (to check).

| Component | Setting | Estimated RSS |
|---|---|---|
| Kernel, systemd, sshd | Debian image | 150–200 MB |
| dockerd, containerd, container shims | `local` log driver | 80–120 MB |
| PostgreSQL 16 | `shared_buffers=64MB`, `max_connections=20`, `work_mem=2MB` | 90–140 MB |
| Redis 7 | `maxmemory 48mb`, `volatile-lru` | 5–20 MB |
| Gunicorn | 1 `gthread` worker, 4 threads, plus the master | 130–170 MB |
| Celery | `--pool=solo` (one process) | 100–140 MB |
| cloudflared | | 20–40 MB |
| Total | | 575–830 MB |

Settings and reasons:

- Gunicorn: one `gthread` worker with 4 threads replaces the two sync workers in `docker-compose.prod.yml`. That is one Python process instead of two, about 100 MB less. The threads cover the blocking Stripe calls. Move to 2 workers only if `free -m` shows more than 250 MB available after a week. `--worker-tmp-dir /dev/shm` keeps the worker heartbeat file in memory.
- Celery: `--pool=solo` runs tasks in the main process. With prefork, `--concurrency=1` still runs two processes. The three email tasks are short and retry every 60 seconds, so one process is enough.
- PostgreSQL: the app opens at most about 6 connections (4 Gunicorn threads, the Celery worker and one `manage.py` run), so `max_connections=20` is enough. `effective_cache_size=256MB` only guides the query planner.
- Redis: `volatile-lru` evicts only keys that have a TTL. Carts have a 7-day TTL and Celery results expire after one day by default. The broker queue keys have no TTL, so they are never evicted. Today's data takes a few MB.
- `mem_limit` per container: a container that grows past its limit is killed on its own. Without it, the kernel's OOM killer chooses the process, and that can be PostgreSQL.
- Swap: a 2 GB swap file with `vm.swappiness=10`.

### CPU

The baseline is 10% of the instance. An idle stack uses a few percent, so burst capacity builds up while nobody visits, and it pays for the image build, migrations and the occasional busy minute. Sustained use above 10% drains it, and once it is empty the instance runs at the baseline. The `BurstCapacityPercentage` metric shows how much is left; [section 13](#13-monitoring-and-logs) puts an alarm on it.

### Disk

40 GB of SSD. Expected use is under 10 GB: the OS takes 2–3 GB, images and build cache 2–3 GB, swap 2 GB, PostgreSQL less than 100 MB, and logs are capped.

## 5. Architecture

```mermaid
flowchart LR
    B["Browser"] -- "/api/*" --> V["Vercel<br/>SPA + rewrite"]
    V -- "HTTPS" --> CF["Cloudflare edge<br/>TLS for urbanattic-api.francocazal.com"]
    ST["Stripe"] -- "webhook, HTTPS" --> CF

    subgraph LS["Lightsail $7, us-east-1, Docker Compose"]
        CD["cloudflared"] --> G["backend<br/>Gunicorn + Django"]
        G --> PG[("postgres")]
        G --> R[("redis")]
        C["celery worker"] --> R
        C --> PG
    end

    CD -- "outbound tunnel" --> CF
    G -- "Checkout Sessions" --> ST
    C -- "email API" --> E["Email provider"]
    G -- "seed and admin uploads" --> S3["S3 portfolio-bucket-franco<br/>product images"]
    B -- "images" --> S3
    LS -- "daily pg_dump" --> S3B["S3 backup bucket<br/>us-east-1"]
```

Region: `us-east-1`, where the media bucket is, so seed and admin uploads stay in the region. São Paulo (`sa-east-1`) also has Lightsail, with half the transfer allowance. It is closer to Paraguay, where the owner is, but the demo's visitors are not mainly in South America, and every upload would cross regions to the bucket. The latency from Paraguay is to measure after setup.

## 6. HTTPS and the public hostname

Both options keep the bundle's public IPv4 address. The backend makes outbound calls to Stripe, the email API and S3, and the instance clones from GitHub. On 2026-11-30, `github.com`, `api.stripe.com`, `api.sendgrid.com` and `s3.amazonaws.com` returned no IPv6 (AAAA) records, so an IPv6-only bundle would not work.

| | A. Caddy and a static IP | B. Cloudflare Tunnel |
|---|---|---|
| Inbound ports | 80 and 443 open to everyone | None. `cloudflared` connects outward. |
| IP address | Static, so the DNS record stays valid. Free while attached. | The default dynamic address. A change after a stop and start does not matter. |
| DNS record | A record set to DNS only (grey cloud) | Proxied CNAME to the tunnel, created by Cloudflare |
| TLS certificate | Let's Encrypt on the instance, renewed by Caddy | Cloudflare edge certificate (Universal SSL) |
| Hostname | `api.urbanattic.francocazal.com` works | Must be a first-level name: `urbanattic-api.francocazal.com` |
| Extra RAM | Caddy, 20–40 MB | cloudflared, 20–40 MB |
| Instance address | Public in DNS, and scanners reach Caddy | Not published |
| Cloudflare settings | Not involved | Bot Fight Mode must be off for the zone (see below) |
| Monthly cost | $0 extra | $0 extra |

Recommendation: option B, Cloudflare Tunnel.

- No inbound ports are open except SSH from the Lightsail console, and the instance address is never published.
- TLS is handled at the Cloudflare edge, and the DNS zone is already on Cloudflare. No certificate state lives on the instance.
- No static IP to forget: one left unattached is charged.

What option B requires:

- A first-level hostname, `urbanattic-api.francocazal.com`. Universal SSL does not cover `api.urbanattic.francocazal.com` when it is proxied, and covering that name needs a paid Cloudflare add-on. The name is already in `frontend/vercel.json` and `backend/.env.production.example`; the Stripe webhook URL takes it in [section 7](#7-stripe-webhook).
- Bot Fight Mode turned off for `francocazal.com`. Cloudflare documents that it cannot be bypassed with WAF custom rules or Page Rules, and that it may challenge API traffic. Both callers of this API are servers: Vercel's rewrite proxy and Stripe. Turning it off affects the whole zone, including the portfolio site.
- No Django changes. Cloudflare sends `X-Forwarded-Proto: https` to the origin, so `SECURE_PROXY_SSL_HEADER` marks requests as secure and `SECURE_SSL_REDIRECT=True` does not loop. `cloudflared` keeps the public `Host` header, which must be in `ALLOWED_HOSTS`. The auth cookies are host-only cookies on the Vercel domain (no `Domain` attribute), so changing the API hostname does not affect login.

Option A stays available as a fallback. The override puts `caddy` behind the `caddy` profile. To use it: create and attach a static IP, open 80 and 443 in the firewall, change the `Caddyfile` host if needed, add a DNS-only A record and run `dc --profile caddy up -d`.

## 7. Stripe webhook

- Endpoint: `https://urbanattic-api.francocazal.com/api/v1/orders/webhook/stripe/`, event `checkout.session.completed`, the only event the backend handles.
- Stripe calls the Cloudflare hostname directly. Vercel is not in this path.
- Each endpoint has its own signing secret (`whsec_...`). It goes into `STRIPE_WEBHOOK_SECRET` in `backend/.env.production`, followed by `dc up -d backend celery`. The view verifies the signature with `stripe.Webhook.construct_event`, so requests that do not come from Stripe get a 400.
- Verify with a test checkout (card `4242 4242 4242 4242`). Then check that the order moves to `processing` and that Stripe's delivery log shows 200. A 403, or an HTML response in the delivery log, means a Cloudflare security feature is challenging Stripe.
- The webhook view uses DRF's default anonymous throttle (50 requests per hour per client). That is not a problem at demo volume, and Stripe retries a 429.

## 8. Email

- The backend sends through anymail's HTTP API over port 443. AWS restricts outbound port 25 by default, which does not affect this path.
- Twilio began retiring SendGrid's free plans on 2025-05-27. Existing free accounts kept sending for 60 days, then sending "will be paused for accounts on all free plans" ([changelog](https://www.twilio.com/en-us/changelog/sendgrid-free-plan)). To check: the plan on the SendGrid account. Without a paid plan, no email is sent. Registration requires email verification, so new users could not log in. The seeded demo user is already verified and still works.
- If the account is free, switch the anymail backend. Resend's free plan allows 3,000 emails a month and 100 a day ([pricing](https://resend.com/pricing)). Anymail supports Resend, Brevo and Amazon SES ([ESP list](https://anymail.dev/en/stable/esps/)). SES is in the same AWS account, but a new SES account starts in the sandbox and needs a production access request before it can send to unverified addresses (to check). The switch changes `requirements.txt` (the anymail extra), `EMAIL_BACKEND` and the API key in `.env.production`, plus the provider's SPF and DKIM records in Cloudflare DNS, so that `noreply@francocazal.com` passes DMARC.

## 9. Secrets

- `backend/.env.production` lives only on the instance. It is in `.gitignore`, and `backend/.dockerignore` keeps it out of the image. Use `chmod 600`, owned by the user who runs compose.
- `/etc/urbanattic/cloudflared.env` holds `TUNNEL_TOKEN`, and `/etc/urbanattic/backup.env` holds the backup user's keys (both `chmod 600`). They are kept separate so the Django containers never receive them, and they are outside the repo checkout so they cannot be committed.
- Lightsail instances cannot take an IAM role, so AWS access goes through access keys on disk. There are two IAM users, each limited to one bucket: the existing media user (`AWS_*` in `.env.production`) and a backup user that can write and read dumps but not delete them ([step 2](#2-backup-bucket-iam-user-and-budgets-owner)).
- Keep a copy of every value in a password manager, so that losing the instance does not lose the secrets. Rotating `SECRET_KEY` invalidates outstanding verification and password-reset links and logs every user out, because SimpleJWT and the signed tokens both use it.
- `production.py` requires `SECRET_KEY` with no fallback (since 2026-12-01). If it is missing from the file, startup fails instead of using the public development key from `base.py`.
- `SEED_ADMIN_PASSWORD` and `SEED_DEMO_PASSWORD` are only read by `manage.py seed`. Remove them from the file after the first seed.
- Do not put secrets in the instance's launch script. Anyone with read access to Lightsail in the account can see it.

## 10. Compose override

[`compose.lightsail.yml`](compose.lightsail.yml) is used together with the base file. It applies the settings from [section 4](#4-does-it-fit-in-1-gb), puts Caddy behind a profile and adds `cloudflared`, pinned to release `2026.11.2` (the latest on 2026-12-01).

- `--env-file backend/.env.production` supplies `DB_NAME`, `DB_USER` and `DB_PASSWORD` for the `${...}` placeholders in the base file, so no shell exports are needed.
- In Compose, an override's `command` replaces the base command instead of appending to it ([merge rules](https://docs.docker.com/reference/compose-file/merge/)).
- Log rotation is configured once for the Docker daemon ([step 6](#6-base-system-on-the-instance)), so the override has no `logging` blocks.
- The backend has no container healthcheck, and Docker Compose does not restart unhealthy containers. The external uptime check in [section 13](#13-monitoring-and-logs) covers this. The health endpoint has no throttle (since 2026-12-01), so frequent checks never get a 429.
- On the instance, add this alias to `~/.bashrc`:

  ```bash
  alias dc='docker compose --env-file backend/.env.production -f docker-compose.prod.yml -f deploy/compose.lightsail.yml'
  ```

## 11. Deploy steps

### 1. Account and billing `[Owner]`

- Use the account that holds `portfolio-bucket-franco`.
- In Billing, Free Tier, see which offer the account has ([section 3](#3-lightsail-facts-verified-2026-12-01)), and check that no other Lightsail instance runs in it.
- Install and configure AWS CLI v2 on the laptop with an admin profile, or do the CLI steps below in the console instead.

### 2. Backup bucket, IAM user and budgets `[Owner]`

```bash
BUCKET=urbanattic-backups-<suffix>   # bucket names are global

aws s3api create-bucket --bucket "$BUCKET" --region us-east-1
aws s3api put-public-access-block --bucket "$BUCKET" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET" --lifecycle-configuration \
  '{"Rules":[{"ID":"expire-dumps","Status":"Enabled","Filter":{"Prefix":"postgres/"},"Expiration":{"Days":30}}]}'

aws iam create-user --user-name urbanattic-backup
aws iam put-user-policy --user-name urbanattic-backup --policy-name urbanattic-backup --policy-document "{
  \"Version\": \"2012-10-17\",
  \"Statement\": [
    {\"Effect\": \"Allow\", \"Action\": [\"s3:PutObject\", \"s3:GetObject\"], \"Resource\": \"arn:aws:s3:::$BUCKET/postgres/*\"},
    {\"Effect\": \"Allow\", \"Action\": \"s3:ListBucket\", \"Resource\": \"arn:aws:s3:::$BUCKET\",
     \"Condition\": {\"StringLike\": {\"s3:prefix\": \"postgres/*\"}}}
  ]
}"
aws iam create-access-key --user-name urbanattic-backup   # save both values for step 7
```

The backup user can create and read dumps under `postgres/` but cannot delete them. The lifecycle rule deletes them after 30 days. Create the budgets from [section 14](#14-cost-guardrails) now as well, before the instance exists.

### 3. Cloudflare Tunnel `[Owner]`

1. In the Cloudflare dashboard, create a tunnel of type `cloudflared` named `urbanattic` (Zero Trust, Networks, Tunnels). Copy its token.
2. Add a published application. Hostname: `urbanattic-api.francocazal.com`. Service: `http://backend:8000`.
3. In the `francocazal.com` zone, turn off Bot Fight Mode if it is on (Security settings, Bot traffic).

### 4. Create the instance `[Owner]`

In the Lightsail console: Create instance, region N. Virginia (`us-east-1a`), Linux/Unix, OS only, Debian (the newest version listed: 13 if it is there, otherwise 12), the $7 bundle with IPv4, name `urbanattic`. Keep the default key pair or upload your own public key.

The same with the CLI, after checking the current IDs:

```bash
aws lightsail get-blueprints --region us-east-1 --query "blueprints[?platform=='LINUX_UNIX' && type=='os'].[blueprintId,name,version]" --output table
aws lightsail get-bundles --region us-east-1 --query "bundles[?price==\`7.0\`].[bundleId,ramSizeInGb,cpuCount,diskSizeInGb]" --output table

aws lightsail create-instances --region us-east-1 --instance-names urbanattic \
  --availability-zone us-east-1a --blueprint-id <debian blueprint> --bundle-id <$7 bundle>
```

Do not create a static IP. The tunnel does not need one, and one left unattached is charged. Do not enable automatic snapshots ([section 12](#12-backups-and-restore-test) covers the data).

### 5. Firewall `[Owner]`

A new instance opens SSH (22) and HTTP (80) to everyone, on IPv4 and on IPv6. This command leaves only SSH from the console's browser client and closes everything else:

```bash
aws lightsail put-instance-public-ports --region us-east-1 --instance-name urbanattic \
  --port-infos '[{"fromPort":22,"toPort":22,"protocol":"tcp","cidrListAliases":["lightsail-connect"]}]'
```

In the console it is the Networking tab: delete the HTTP rule and restrict SSH to the Lightsail browser SSH, on both firewalls. To use an SSH client from the laptop, add the laptop's current IP to the SSH rule while working, then remove it. Option B needs no rule for 80 or 443.

Connect with Connect using SSH in the console. The default user on Debian images is `admin`.

### 6. Base system (on the instance)

```bash
sudo apt-get update && sudo apt-get -y upgrade
sudo apt-get install -y ca-certificates curl git unzip unattended-upgrades
systemctl is-enabled unattended-upgrades   # to check: enabled on the Lightsail image

# Swap: a safety net against OOM kills
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf && sudo sysctl --system

# Cap the journal
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=200M\n' | sudo tee /etc/systemd/journald.conf.d/size.conf
sudo systemctl restart systemd-journald

# AWS CLI v2, for the backups
curl -fsSL https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o /tmp/awscliv2.zip
unzip -q /tmp/awscliv2.zip -d /tmp && sudo /tmp/aws/install && rm -rf /tmp/aws /tmp/awscliv2.zip
aws --version
```

Install Docker from Docker's apt repository ([Debian guide](https://docs.docker.com/engine/install/debian/)):

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Rotate container logs: 10 MB x 3 files per container
sudo tee /etc/docker/daemon.json <<'EOF'
{ "log-driver": "local", "log-opts": { "max-size": "10m", "max-file": "3" } }
EOF
sudo systemctl restart docker
sudo usermod -aG docker "$USER"   # log out and back in
```

The `local` log driver rotates on its own ([docs](https://docs.docker.com/engine/logging/drivers/local/)), and `docker logs` keeps working.

### 7. Code and secrets (on the instance)

```bash
sudo mkdir -p /opt/urbanattic && sudo chown "$USER": /opt/urbanattic
git clone https://github.com/FrancoCazal/UrbanAttic.git /opt/urbanattic
cd /opt/urbanattic
cp backend/.env.production.example backend/.env.production
chmod 600 backend/.env.production
nano backend/.env.production

sudo mkdir -p /etc/urbanattic
echo 'TUNNEL_TOKEN=<token from step 3>' | sudo tee /etc/urbanattic/cloudflared.env > /dev/null
sudo tee /etc/urbanattic/backup.env > /dev/null <<'EOF'
AWS_ACCESS_KEY_ID=<backup user key from step 2>
AWS_SECRET_ACCESS_KEY=<backup user secret from step 2>
AWS_DEFAULT_REGION=us-east-1
BACKUP_BUCKET=urbanattic-backups-<suffix>
EOF
sudo chown "$USER": /etc/urbanattic/*.env && sudo chmod 600 /etc/urbanattic/*.env
```

Values to set in `backend/.env.production`:

| Variable | Value |
|---|---|
| `SECRET_KEY` | `python3 -c "import secrets; print(secrets.token_urlsafe(64))"` |
| `ALLOWED_HOSTS` | `urbanattic-api.francocazal.com` (already in the example) |
| `DB_PASSWORD` | `openssl rand -base64 32` |
| `CORS_ALLOWED_ORIGINS` | `https://urbanattic.vercel.app`, plus the custom frontend domain if one is added |
| `FRONTEND_URL` | `https://urbanattic.vercel.app` until a custom frontend domain resolves |
| `STRIPE_*` | Test keys. `STRIPE_WEBHOOK_SECRET` comes in step 10. |
| Email | The provider key from [section 8](#8-email) |
| `AWS_*` | The media user's keys (to check that they are still valid) |
| `SEED_ADMIN_PASSWORD`, `SEED_DEMO_PASSWORD` | For the first seed only |

### 8. Build, migrate, seed, start (on the instance)

```bash
cd /opt/urbanattic
dc build                      # a few minutes; it spends burst capacity; collectstatic runs here
dc up -d postgres redis
dc run --rm backend python manage.py migrate
dc run --rm backend python manage.py seed    # uploads the seed images to S3
dc up -d                      # backend, celery, cloudflared (caddy stays off)
dc ps
```

`collectstatic` has no separate step. `backend/Dockerfile` runs it during the build, and Whitenoise serves the result.

### 9. Restart behaviour

Every service has `restart: unless-stopped`, and the Docker package enables `docker.service` at boot, so the stack comes back after a reboot without a systemd unit. Test it once with `sudo reboot` and then `dc ps`. A service stopped with `dc stop` stays stopped after a reboot.

### 10. Verify, then point Vercel and Stripe at the new host

```bash
# On the instance, past the tunnel:
dc exec backend python -c "import urllib.request as u; print(u.urlopen(u.Request('http://127.0.0.1:8000/api/v1/health/', headers={'Host': 'urbanattic-api.francocazal.com', 'X-Forwarded-Proto': 'https'})).read().decode())"

# From a laptop, through Cloudflare:
curl -i https://urbanattic-api.francocazal.com/api/v1/health/
```

Expected: `200` with `"status": "healthy"`.

- Vercel: the rewrite in `frontend/vercel.json` already points to the new hostname. Vercel redeploys on push. Check `VITE_API_URL` in the Vercel project settings (expected `/api/v1`) and `curl -i https://urbanattic.vercel.app/api/v1/health/`.
- `[Owner]` Stripe: create the webhook endpoint from [section 7](#7-stripe-webhook). Put its secret in `.env.production` and run `dc up -d backend celery`.
- End to end: register with a real address, receive the verification email, log in, add to the cart, pay with `4242 4242 4242 4242`, receive the order email, and see the order in `processing`.

### Redeploy after a push

```bash
cd /opt/urbanattic && git pull
dc build backend celery
dc run --rm backend python manage.py migrate
dc up -d
docker image prune -f
```

## 12. Backups and restore test

A daily custom-format `pg_dump` goes to the backup bucket from step 2. The dump is a few MB at most, so 30 days of dumps cost cents in S3 and a negligible share of the transfer allowance. Redis holds only carts and Celery state, and it is not backed up. Lightsail snapshots would also work, at $0.05 per GB-month, but they copy the whole disk; the dump plus these steps rebuild the instance.

`/usr/local/bin/urbanattic-backup`:

```bash
#!/usr/bin/env bash
# Dump PostgreSQL and upload the dump to S3.
set -euo pipefail

set -a; . /etc/urbanattic/backup.env; set +a
OUT_DIR=/var/backups/urbanattic
FILE="$OUT_DIR/urbanattic-$(date -u +%Y%m%dT%H%M%SZ).dump"

cd /opt/urbanattic
docker compose --env-file backend/.env.production \
  -f docker-compose.prod.yml -f deploy/compose.lightsail.yml \
  exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --format=custom --no-owner' \
  > "$FILE"

# A custom-format dump starts with "PGDMP"; anything else means pg_dump failed.
head -c 5 "$FILE" | grep -q PGDMP

aws s3 cp "$FILE" "s3://$BACKUP_BUCKET/postgres/" --only-show-errors
find "$OUT_DIR" -name 'urbanattic-*.dump' -mtime +7 -delete
```

The dump runs inside the container and uses its `POSTGRES_USER` and `POSTGRES_DB` variables. The script sources only `backup.env`, never `.env.production`, because values such as `DEFAULT_FROM_EMAIL=Urban Attic <...>` break shell parsing.

A systemd timer runs it, so there is no dependency on cron being installed:

```ini
# /etc/systemd/system/urbanattic-backup.service
[Unit]
Description=Dump PostgreSQL to S3
After=docker.service network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=admin
ExecStart=/usr/local/bin/urbanattic-backup
```

```ini
# /etc/systemd/system/urbanattic-backup.timer
[Timer]
OnCalendar=*-*-* 06:15:00 UTC
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo install -d -o "$USER" /var/backups/urbanattic
sudo chmod 755 /usr/local/bin/urbanattic-backup
sudo systemctl daemon-reload && sudo systemctl enable --now urbanattic-backup.timer
sudo systemctl start urbanattic-backup.service && journalctl -u urbanattic-backup -n 20
```

### Restore test (monthly, and once right after setup)

```bash
cd /opt/urbanattic
set -a; . /etc/urbanattic/backup.env; set +a
LATEST=$(aws s3 ls "s3://$BACKUP_BUCKET/postgres/" | sort | tail -n 1 | awk '{print $4}')
aws s3 cp "s3://$BACKUP_BUCKET/postgres/$LATEST" /tmp/restore-test.dump --only-show-errors
dc exec -T postgres sh -c 'dropdb -U "$POSTGRES_USER" --if-exists restore_test && createdb -U "$POSTGRES_USER" restore_test'
dc exec -T postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d restore_test --no-owner' < /tmp/restore-test.dump
COUNTS="select (select count(*) from products_product), (select count(*) from orders_order), (select count(*) from users_user)"
dc exec -T -e COUNTS="$COUNTS" postgres sh -c 'psql -U "$POSTGRES_USER" -d restore_test -tAc "$COUNTS"'
dc exec -T -e COUNTS="$COUNTS" postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -tAc "$COUNTS"'
dc exec -T postgres sh -c 'dropdb -U "$POSTGRES_USER" restore_test'
rm /tmp/restore-test.dump
```

The two lines of counts should match, apart from orders created since the dump.

### Full restore on a new instance

Run steps 4–7, then `dc up -d postgres`. Then run `pg_restore --clean --if-exists --no-owner -d "$POSTGRES_DB"` from the latest dump, using the same `exec -T` form as above. Finish with `dc run --rm backend python manage.py migrate` and `dc up -d`. Do not run `seed` on a restored database. Uploaded media stay in S3 and need no restore.

## 13. Monitoring and logs

- Container logs: `dc logs -f --tail=100 backend` and the same for `celery`. The daemon setting caps each container at 3 files of 10 MB. The journal is capped at 200 MB.
- Lightsail alarms `[Owner]` (free): add an email notification contact in `us-east-1`, then three alarms on the instance's Metrics tab: instance status check failures, system status check failures, and `BurstCapacityPercentage` below 20% for 30 minutes.
- Uptime of the API `[Owner]`: the alarms watch the instance, not the app. Something outside has to call `https://urbanattic-api.francocazal.com/api/v1/health/` and alert when it is not 200 with `healthy` in the body. The endpoint returns 503 when the database or Redis is down, so it covers those too. Options, to choose:
  - A scheduled GitHub Actions workflow in this public repo, every 30 minutes, that fails on a bad answer. GitHub emails the owner on failure. GitHub disables scheduled workflows in public repos after 60 days without activity in the repo.
  - A free external monitor such as UptimeRobot (another account).
  - Route 53 health checks, the AWS option, which are billed per check (price to check).
- Tunnel status: the Cloudflare dashboard shows whether the tunnel is healthy.
- Memory: Lightsail does not graph memory. Weekly manual check during the first month:

  ```bash
  free -m; swapon --show; df -h /
  docker stats --no-stream
  docker system df
  journalctl -k --since -7d | grep -i 'out of memory' || true
  docker inspect -f '{{.Name}} OOMKilled={{.State.OOMKilled}}' $(docker ps -aq)
  ```

## 14. Cost guardrails

Expected monthly bill:

| Item | Expected use | Cost |
|---|---|---|
| Lightsail $7 bundle, `us-east-1` | 1 instance, 24/7 | $7, or $0 while a free offer covers it |
| Public IPv4 | Included in the bundle | $0 |
| Data transfer | A few GB of the 2 TB (estimate) | $0 |
| Static IP | None | $0 |
| Snapshots | None | $0 |
| Backups in S3 | Under 100 MB, about 30 uploads | Under $0.01 |
| Lightsail alarms | 3 | $0 |
| Budgets (no actions) | 2 | $0 |
| Cloudflare Tunnel | 1 tunnel | $0 |
| Total | | about $7 a month |

Outside this instance: the media bucket (existing), the email provider ([section 8](#8-email)) and Vercel Hobby.

Budgets `[Owner]` (Billing, Budgets). Budgets only send alerts and do not stop spending.

- `urbanattic-lightsail`: cost budget filtered to Amazon Lightsail, $8 a month. Alerts at 100% actual and 100% forecasted. Everything this plan could add by mistake is billed under Lightsail: a second instance, an unattached static IP, snapshots, transfer past the allowance.
- `account-total`: cost budget for the whole account, set to the current monthly spend (from Cost Explorer) plus $8. It catches charges outside Lightsail.

Rules that keep the bill at the bundle price:

- One instance. A larger bundle is a decision, not a fix for a busy day.
- No static IP while the tunnel is in use. If option A is used, keep the static IP attached.
- No automatic snapshots, no Lightsail managed database, no load balancer.
- During the first month, check Billing, Bills every week. The only Lightsail line should be the bundle. The first check is 48 hours after creating the instance.
- If a free offer covers the instance, note the date it ends: the $7 starts then.

## 15. Risks and limits

| Risk | Effect | Mitigation |
|---|---|---|
| Out of memory | The kernel or a cgroup kills a process. With `restart: unless-stopped` it comes back, after downtime. | The settings in section 4, `mem_limit`, swap, and the weekly check. If OOM kills repeat, lower `GUNICORN_THREADS`, move PostgreSQL to Neon, or move to the $12 bundle (2 GB) from a snapshot. |
| CPU after the burst | With burst capacity spent, the instance runs at its 10% baseline: slow responses, slow startup and migrations. | Demo traffic only. No load tests against this host. The burst alarm in section 13. |
| Free offer ending | The bill goes from $0 to $7 a month. | Note the date (section 14). The budget forecasts it. |
| Keys on disk | Lightsail has no instance role, so a compromised instance exposes the media and backup keys. | One IAM user per bucket with only what it needs; the backup user cannot delete. Rotate the keys if the instance is compromised. |
| Latency from Paraguay | Each API call goes browser, Vercel, Cloudflare, `us-east-1` and back. | Measure with `curl -w '%{time_total}'` from Paraguay after setup (to check). |
| Single instance, single zone | A zone outage or a lost instance means downtime. | Daily dumps in S3 and the full-restore procedure. Secrets kept in a password manager. |
| Bot Fight Mode on the zone | Stripe or Vercel requests get challenged and checkout or the store fails. | Keep it off. Watch Stripe's delivery log. |
| Email provider | With a free SendGrid account, nothing is sent and new users cannot verify. | Section 8. |
| Throttle identity behind two proxies | DRF builds the client key from `X-Forwarded-For`. If Vercel does not forward the visitor's IP, every visitor shares one 50 requests per hour anonymous bucket. | To check after go-live, with two visitors on different networks. |
| Public Django admin | `/admin/` is reachable on the API host. | Strong admin password. Moving the admin URL is a separate change. |
| OS patches | Lightsail does not patch an instance after creating it. | `unattended-upgrades` (check that it is enabled). Reboot after kernel updates. |

## 16. Alternatives considered

| Option | Decision |
|---|---|
| Free `e2-micro` on Google Cloud (plan of 2026-11-30) | Not chosen. Franco decided on 2026-12-01 to run the backend on AWS, in the account that holds the media bucket. Kept from that plan: the 1 GB tuning, the Cloudflare Tunnel, the dumps with a restore test, the budgets and the repo changes. Its cost was about $3.60 a month for the IPv4 address, with 0.25 vCPU sustained and a slower `pd-standard` disk. |
| EC2 `t3.micro` | Not chosen. Free only within the legacy 12-month Free Tier. Otherwise the instance, the public IPv4 address ($0.005 an hour since 2024) and the EBS volume are billed separately and add up to more than the $7 bundle (to check). It would allow an IAM instance role and SSM Session Manager. |
| Lightsail $12 bundle (2 GB) | Not now. It removes the memory pressure. Moving is a snapshot and a new instance from it. |
| Lightsail container service | No. A 1 GB node costs $10 a month with 0.25 vCPU, and PostgreSQL would still need a host. |
| Lightsail managed database | No. From $15 a month (to check), more than the instance. |
| IPv6-only bundle (cheaper) | No. GitHub, Stripe, SendGrid and the default S3 endpoint have no AAAA records. |
| Neon free Postgres (1 GB per project, 100 CU-hours a month, suspends after 5 minutes idle) | Not now. It would free about 100 MB, but adds a cold start after idle periods and a network hop on every query. It is the fallback if memory turns out too tight. |
| Upstash Redis free (500K commands a month, 250 MB) | No. The Celery worker sends broker commands continuously, even when idle, which uses up the monthly quota (actual rate to check). |
| Caddy and a static IP | Kept as a fallback, behind the `caddy` profile. Section 6 has the comparison. |

## 17. Repo changes this plan needs

1. `deploy/compose.lightsail.yml` (new): the override from section 10. Done 2026-12-01.
2. `frontend/vercel.json`: rewrite destination `https://urbanattic-api.francocazal.com/api/$1`. Done 2026-12-01.
3. `backend/.env.production.example`: `ALLOWED_HOSTS=urbanattic-api.francocazal.com`, the SSL comment names Cloudflare, and the `SEED_*` variables with a note that they are only needed for the first seed. Done 2026-12-01.
4. `backend/config/settings/production.py`: `SECRET_KEY = config('SECRET_KEY')`, with no fallback. Done 2026-12-01.
5. `backend/apps/core/views.py`: `throttle_classes = ()` on `HealthCheckView`. Done 2026-12-01.
6. Email: if SendGrid is not on a paid plan, the anymail extra in `requirements.txt` and the `EMAIL_BACKEND` and `DEFAULT_FROM_EMAIL` settings (section 8). Pending the owner's choice.
7. This document. Done 2026-12-01.
8. `README.md`: the Infrastructure row names Lightsail (done 2026-12-01). The "Live demo offline" note changes once the backend is live.
9. Optional: slim `backend/Dockerfile` (`gcc` and `libpq-dev` are not needed with `psycopg2-binary`, and the test packages are not needed in production). Add a CI job that pushes the image to GHCR so the instance only pulls. Remove the Railway-era `Dockerfile.prod` and `Procfile`.
10. Optional: the scheduled uptime workflow from section 13, if that option is chosen.

## 18. Checklist

Owner = the account holder (Franco). Unmarked steps run on the instance.

- [ ] `[Owner]` In the bucket's account, check the Free Tier offer and that no other Lightsail instance runs.
- [ ] `[Owner]` Decide the email provider (SendGrid paid, Resend, Brevo or SES). Add its DNS records in Cloudflare.
- [ ] `[Owner]` Push the repo changes 1–5 and 7–8 (and 6 if chosen).
- [ ] `[Owner]` Create the backup bucket with its lifecycle rule, the backup IAM user and its key, and the two budgets.
- [ ] `[Owner]` Create the Cloudflare Tunnel and the `urbanattic-api.francocazal.com` published application. Turn off Bot Fight Mode.
- [ ] `[Owner]` Create the instance (`us-east-1a`, Debian, $7 bundle) without a static IP.
- [ ] `[Owner]` Firewall: only SSH from `lightsail-connect`, on IPv4 and IPv6.
- [ ] Base system: updates, swap, journald cap, AWS CLI, Docker, daemon log rotation.
- [ ] Clone to `/opt/urbanattic`. Write `backend/.env.production`, `/etc/urbanattic/cloudflared.env` and `/etc/urbanattic/backup.env` (`chmod 600`).
- [ ] Build, migrate, seed, start. `dc ps` shows all services up.
- [ ] The health check returns 200 on the instance and through Cloudflare.
- [ ] `[Owner]` Vercel redeploys with the new rewrite. Check `VITE_API_URL` in the Vercel project settings (expected `/api/v1`).
- [ ] `[Owner]` Stripe webhook endpoint created. Its secret is in `.env.production` and the backend and celery services are restarted.
- [ ] End-to-end test: register, verify, log in, cart, pay, order email, order in `processing`.
- [ ] Remove the `SEED_*` passwords from `.env.production`. Store all secrets in a password manager.
- [ ] Backup timer enabled. The first backup is in the bucket. The first restore test passes.
- [ ] `[Owner]` Lightsail alarms and the uptime check created.
- [ ] `sudo reboot`: the stack comes back.
- [ ] `[Owner]` 48 hours later: the bill shows only the bundle under Lightsail.
- [ ] One week later: `free -m` and `docker stats` against the budget in section 4. Adjust the Gunicorn workers if needed.
- [ ] `[Owner]` Delete the old Railway project, if it still exists.
- [ ] `[Owner]` Update the README's demo note and the portfolio site, which says the demo is offline.

## 19. To check

- The memory figures in section 4 are estimates. Measure them.
- Which free offer the account has, whether the $7 bundle is eligible, and when it ends.
- The Debian versions in the Lightsail blueprint list, and that `unattended-upgrades` is enabled on the image.
- That `lightsail-connect` keeps the console's browser SSH working after step 5.
- Latency from Paraguay to `us-east-1`.
- Whether Vercel's external rewrite forwards the visitor's IP in `X-Forwarded-For`.
- The Bot Fight Mode setting on `francocazal.com`.
- The SendGrid plan, or SES sandbox status if SES is chosen.
- That the media user's AWS keys and the S3 bucket are still valid.
- `VITE_API_URL` on Vercel.
- Whether the Railway database had data worth exporting. Otherwise start from `seed`.
- Cloudflare's current terms for Tunnel. The docs say "Available on all plans", and the "no cost" statement comes from a 2021 blog post.
- The current price of a Lightsail managed database and of the EC2 option, if either is reconsidered.

## Sources

Checked on 2026-12-01.

- Lightsail pricing: https://aws.amazon.com/lightsail/pricing/
- Lightsail baseline CPU and burst: https://docs.aws.amazon.com/lightsail/latest/userguide/baseline-cpu-performance.html
- Identify Lightsail bursting ($7 plan baseline): https://docs.aws.amazon.com/lightsail/latest/userguide/identifying-instance-burst.html
- Lightsail burst accrual: https://docs.aws.amazon.com/lightsail/latest/userguide/cpu-burst-capacity-accrual.html
- Lightsail static IPs: https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-static-ip-addresses-in-amazon-lightsail.html
- Lightsail firewalls: https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-firewall-and-port-mappings-in-amazon-lightsail.html
- PutInstancePublicPorts: https://docs.aws.amazon.com/lightsail/2016-11-28/api-reference/API_PutInstancePublicPorts.html
- PortInfo (`lightsail-connect`): https://docs.aws.amazon.com/lightsail/2016-11-28/api-reference/API_PortInfo.html
- Lightsail alarms: https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-configure-status-check-alarms.html
- Lightsail notifications: https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-notifications
- Lightsail 3-month trial (re:Post): https://repost.aws/questions/QUpFavvwiBQ7qouYP9EqVTUw/how-does-exactly-3-months-trial-of-lightsail-work
- AWS Free Tier update of 2025-07-15: https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan
- AWS Budgets FAQ: https://aws.amazon.com/aws-cost-management/aws-budgets/faqs/
- Cloudflare Tunnel: https://developers.cloudflare.com/tunnel/
- Cloudflare blog, free tunnels: https://blog.cloudflare.com/tunnel-for-everyone
- Universal SSL limitations: https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/
- Bot Fight Mode: https://developers.cloudflare.com/bots/get-started/bot-fight-mode/
- cloudflared releases: https://github.com/cloudflare/cloudflared/releases
- Docker on Debian: https://docs.docker.com/engine/install/debian/
- Docker `local` logging driver: https://docs.docker.com/engine/logging/drivers/local/
- Compose merge rules: https://docs.docker.com/reference/compose-file/merge/
- SendGrid free plan retirement: https://www.twilio.com/en-us/changelog/sendgrid-free-plan
- Resend pricing: https://resend.com/pricing
- Anymail supported ESPs: https://anymail.dev/en/stable/esps/
- Neon pricing: https://neon.com/pricing
- Upstash Redis pricing: https://upstash.com/pricing/redis
