# Remote Install (New Host and Traffic Cutover)


This runbook covers an explicitly authorized new host or traffic migration with an Apache edge and AWS Elastic IP cutover. Routine releases use the existing host and the [production release procedure](Deployment-Guide#build-and-image-verification); they do not repeat host bootstrap or move an IP. Use the actual host, domain, image revision, and private configuration for your deployment; the named site below is an example of this topology. [Deployment Guide](Deployment-Guide) explains the supported runtime and verification boundary.

## Outcome

After this guide:

1. New production host is fully bootstrapped before traffic cutover.
2. App runs in Docker Compose (`mofacts`, authenticated `mongodb`, replica-set initialization, and authenticated `redis`).
3. Apache + Let's Encrypt serves HTTPS on `mofacts.optimallearning.org`.
4. Elastic IP reassociation is used for fast cutover and rollback.

## Deployment Model

- App container: `mofacts` on `3000`.
- MongoDB, Redis, private settings and readiness follow the [Compose runtime contract](Deployment-Guide#runtime-contract).
- Edge proxy: **Apache** on host (`80/443`) to `127.0.0.1:3000`.
- TLS: Certbot (`python3-certbot-apache`).
- Traffic switch: Elastic IP reassociation.

Core assets from the canonical deployment workflow:

- Compose: `deploy/docker-compose.yml`
- Production template: `deploy/.env.self-hosted.example`; production uses a private populated env file
- Deploy validator: `deploy/server-deploy-validate.sh`

## Critical Sequencing

Do this in order:

1. Select the immutable image set already qualified on staging2 through the [complete-system release procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/complete-system-release.md). Do not rebuild a separate production image.
2. Bootstrap new host completely (Docker + Apache + TLS + app running).
3. Validate host security, exact images, authenticated readiness and learner behavior; preserve the complete recovery unit and reconcile data ownership before cutover.
4. Reassociate Elastic IP last.

Do **not** move Elastic IP before step 2 is complete.

## Prerequisites

- A host sized for your workload, database, and configured password hashing; a historical staging instance size does not establish production capacity.
- Security group inbound:
  - SSH only through the approved management path; the managed MoFaCTS hosts use restricted private management access. Do not open public SSH merely to follow this example.
  - `80` from anywhere
  - `443` from anywhere
- SSH key for instance login.
- Domain in DNS (`mofacts.optimallearning.org`).
- Qualified immutable image references and matching source, scan, receipt and applicable audit evidence; a mutable tag alone is insufficient.

## Host Bootstrap (One-Time Per New Server)

### 1) Install Docker + Compose

Install Docker Engine and the Compose plugin from Docker's package repository for the host's Ubuntu release. Verify the daemon and plugin before preparing the runtime directory. [Docker Engine installation for Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-apt-repository)

```bash
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
```

### 2) Prepare runtime directory

```bash
sudo mkdir -p /var/www/mofacts
sudo chown ubuntu:ubuntu /var/www/mofacts
```

### 3) Copy runtime files to server

Preserve the deployment directory layout under `/var/www/mofacts`, including `deploy/docker-compose.yml`, `deploy/mongodb/`, `deploy/mongo-init/`, and the deployment/backup scripts used by your operating procedure. The Compose file resolves its script mounts relative to its own directory; copying only the YAML is insufficient.

Follow [Prepare configuration](Deployment-Guide#prepare-configuration). Set `MOFACTS_HTTP_BIND=127.0.0.1:3000` for the Apache proxy on this host. Keep MongoDB and Redis on the internal network.

For a new replica set, the repository's `New-MongoReplicaSetKeyfile.ps1` generates a private keyfile without overwriting an existing one. Retain it securely. Converting an existing standalone database requires the maintenance/backup procedure in `deploy/README.md`; do not treat initialization of an empty database as verification of an existing-data conversion.

### 4) Start containers

Check free space and verify that the private environment/Compose selection
resolves every service to its qualified immutable digest before pulling. These
commands initialize an approved new host; they are not an existing-database
migration or a substitute for the managed production release checks.

```bash
cd /var/www/mofacts/deploy
sudo docker compose --env-file .env.self-hosted -f docker-compose.yml pull
sudo docker compose --env-file .env.self-hosted -f docker-compose.yml up -d --no-build --pull never
```

### 5) Validate app locally

```bash
cd /var/www/mofacts/deploy
sudo docker compose --env-file .env.self-hosted -f docker-compose.yml ps
sudo docker logs --tail 120 mofacts
curl --fail --silent --show-error http://127.0.0.1:3000/health
```

## Apache HTTPS edge

Apache terminates HTTPS and forwards application traffic and WebSocket connections to the loopback application port.

### 1) Install Apache + Certbot and required modules

```bash
sudo apt-get update
sudo apt-get install -y apache2 certbot python3-certbot-apache
sudo a2enmod proxy proxy_http proxy_wstunnel ssl rewrite headers
```

### 2) Configure HTTP vhost

`/etc/apache2/sites-available/000-default.conf`:

```apache
<VirtualHost *:80>
  ServerName mofacts.optimallearning.org
  ServerAlias mofacts.optimallearning.org

  ProxyPass / http://127.0.0.1:3000/
  ProxyPassReverse / http://127.0.0.1:3000/
  ProxyPreserveHost on

  RewriteEngine on
  RewriteCond %{SERVER_NAME} =mofacts.optimallearning.org
  RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```

Apply:

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### 3) Issue TLS cert

For an Elastic IP replacement, the public domain still reaches the old host while the new host is prepared. Obtain the new host's certificate with DNS-01 using an automated plugin for the actual DNS provider, then configure Apache with the resulting certificate paths. DNS-01 verifies a DNS record and can validate a host before public web traffic reaches it. Use narrowly scoped DNS credentials and configure renewal. [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/) · [Certbot DNS plugins](https://eff-certbot.readthedocs.io/en/stable/using.html#dns-plugins)

The Apache HTTP-01 command below applies only when public validation requests for the domain already reach this host on port 80. It cannot issue the new host's certificate while those requests still reach the old host. Do not move production traffic early merely to satisfy this command.

```bash
sudo certbot --apache -d mofacts.optimallearning.org \
  --redirect
```

Expected cert files:

- `/etc/letsencrypt/live/mofacts.optimallearning.org/fullchain.pem`
- `/etc/letsencrypt/live/mofacts.optimallearning.org/privkey.pem`

### 4) Ensure Meteor proxy directives exist on HTTPS vhost

If DNS-01 provided the certificate, create `/etc/apache2/sites-available/000-default-le-ssl.conf` with a `<VirtualHost *:443>` block. Set `ServerName` to the covered hostname, `SSLEngine on`, and `SSLCertificateFile` and `SSLCertificateKeyFile` to the issued full chain and private key. Enable it with `sudo a2ensite 000-default-le-ssl.conf`. When Certbot's Apache installer created the site, edit its existing HTTPS block. [Apache TLS configuration](https://httpd.apache.org/docs/2.4/ssl/ssl_howto.html#configexample)

Put these directives inside the HTTPS virtual host.

```apache
RequestHeader set X-Forwarded-Proto "https"
RequestHeader set X-Forwarded-Port "443"
Header always set Content-Security-Policy "default-src 'self'; script-src 'self' 'wasm-unsafe-eval' https://www.youtube.com/iframe_api https://www.youtube.com/s/player/; style-src 'self' https://fonts.googleapis.com; style-src-attr 'unsafe-inline'; img-src 'self' data: blob: https://d2xvti2irp4c7t.cloudfront.net https://i.ytimg.com/vi/; font-src 'self' data: https://fonts.gstatic.com; connect-src 'self' wss://mofacts.optimallearning.org https://noembed.com/embed https://cdn.plyr.io/3.8.4/plyr.svg; media-src 'self' blob: data: https://d2xvti2irp4c7t.cloudfront.net https://cloud.google.com https://docs.cloud.google.com; worker-src 'self' blob:; frame-src 'self' https://www.youtube-nocookie.com https://d2xvti2irp4c7t.cloudfront.net https://plot.ly https://cran.r-project.org; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; form-action 'self'" "expr=-z resp('Content-Security-Policy')"

ProxyPass /websocket ws://127.0.0.1:3000/websocket
ProxyPassMatch ^/sockjs/(.*)/websocket ws://127.0.0.1:3000/sockjs/$1/websocket

ProxyPass / http://127.0.0.1:3000/
ProxyPassReverse / http://127.0.0.1:3000/
ProxyPreserveHost on

SetEnv proxy-initial-not-pooled 1
SetEnv proxy-nokeepalive 1
```

Reload:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

The conditional header preserves a Content-Security-Policy supplied by the application and adds the site default only when none is present. This is necessary for [packaged simulations](PhET-Simulation-Pilot#production-response-policy-ownership), whose sandboxed HTML permits same-site framing while the main page forbids framing. Check both responses after proxy changes and require one effective policy for each.

The bounded expression interpreter is the only supported runtime for authored probability formulas and adaptive rules. Run the admin Deployment Readiness check and require `tdf.expressions` to pass before deployment. The CSP must not include `unsafe-eval`; invalid expressions fail explicitly instead of entering a JavaScript execution path.

The production CSP permits WebAssembly compilation for Anki import through the `wasm-unsafe-eval` source in `script-src`; the separate `unsafe-eval` permission remains prohibited. Voice previews load samples directly from `https://docs.cloud.google.com`; allow that host in `media-src`. The displayed production policy also retains its existing `https://cloud.google.com` media allowance. A redirect through that host is no longer required by the preview implementation.

Use `C:\dev\mofacts_config\production\apache\000-default-le-ssl.conf` as the canonical production policy. YouTube video lessons need the iframe API and versioned player scripts in `script-src`, thumbnail images in `img-src`, and Plyr's title metadata and control-icon requests in `connect-src`, using the exact HTTPS paths shown above. Review the versioned icon URL when upgrading Plyr. Playback remains inside the `www.youtube-nocookie.com` iframe. A frame allowance alone leaves lessons at “Loading video…”. After applying the policy, verify the served header and test player readiness, playback, timestamp questions, and the completion gate.

### 5) Validate edge

```bash
sudo ss -ltnp | egrep ':80|:443|:3000'
curl -I http://localhost:80
curl --resolve mofacts.optimallearning.org:443:127.0.0.1 -I https://mofacts.optimallearning.org
curl -I https://mofacts.optimallearning.org
```

The `--resolve` request checks the new local Apache instance with the intended hostname and certificate validation, independently of public DNS. Repeat from an authorized external test machine using the new host's reachable address before cutover. The ordinary domain request still checks the currently routed host.

## Ongoing Deploy (No Source Build On Server)

For an existing self-hosted Compose stack, run as an account that can use Docker. Set `release_image` to the published digest-addressed image and `readiness_command` to the reviewed command for this installation. The script runs that command after starting the service, so prepare it before invoking the deploy validator. Use the [hosted production procedure](Deployment-Guide#build-and-image-verification) for the managed MoFaCTS site.

```bash
cd /var/www/mofacts/deploy
set -a
source ./.env.self-hosted
set +a
: "${release_image:?Set release_image to the accepted digest-addressed image}"
: "${readiness_command:?Set readiness_command to the reviewed local check}"
bash ./server-deploy-validate.sh \
  --compose-file docker-compose.yml \
  --service mofacts \
  --image "$release_image" \
  --require-readiness \
  --readiness-command "$readiness_command"
```

What this does:

1. Preflight checks (`docker`, compose, file presence).
2. Pull target image.
3. Update app service via compose override.
4. Verify container reaches `running`.
5. Attempt rollback to the prior image if the replacement fails to reach `running` and a distinct prior image is known.

The script defaults to a different Compose filename, so pass the canonical file explicitly. It does not load `.env.self-hosted` itself; the example exports the existing private environment first. `running` is a process state, not functional readiness. Use `--require-readiness --readiness-command` with a reviewed command for required functional checks. A readiness-command failure occurs after startup and does not automatically roll back; the operator owns that recovery decision.

## Cutover (Elastic IP)

1. Verify the new host using the intended hostname and certificate, then record the previous host, image, and database recovery point. Confirm which database will receive learner writes during the switch.
2. Reassociate the production Elastic IP to the new instance. [AWS Elastic IP association](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-associating)
3. Re-test:
   - `https://mofacts.optimallearning.org`
   - OAuth sign-in
   - admin pages and core learner path

If AWS reports an existing association, verify the source and destination instances and the account's reassociation permission. Use **Allow reassociation** for the intended switch while retaining the prior host for rollback.

## Fast Rollback

Keep the previous host and its configuration available until acceptance. Reassociation switches the network destination. If the new host has already accepted writes to a different database or asset store, preserve that state and follow the deployment's data recovery plan before returning write traffic to the previous host. Verify HTTPS, sign-in, and the learner path after rollback.

## Post-Cutover Checklist

1. Complete immediate production acceptance and record it. Ongoing log/restart monitoring is separate; no fixed multi-hour wait is a release gate.
2. Retain the previous host and recovery unit until the authorized recovery/retention decision permits cleanup.
3. Stop or terminate the old instance only with the applicable authorization and after verifying data ownership, retained backups and resource dependencies. Termination is irreversible.

## AWS Cleanup Notes

- Terminated instances are not restartable.
- You may still need to clean up separately:
  - unattached EBS volumes
  - snapshots
  - unused Elastic IPs
- Snapshot deletion may fail if referenced by an AMI; deregister AMI first.

## Troubleshooting

- `redirect_uri_mismatch` (Google): callback URL mismatch.
  - Ensure authorized redirect URI includes:
    - `https://mofacts.optimallearning.org/_oauth/google`
- Microsoft OAuth callback mismatch:
  - In Azure App Registration -> Authentication -> Web redirect URIs, ensure:
    - `https://mofacts.optimallearning.org/_oauth/microsoft`
  - If staging shares the same app registration, also keep:
    - `https://staging.optimallearning.org/_oauth/microsoft`
- `503` from Apache while container running: app container crash loop or proxy target unavailable.
- Startup crash `Match error: Expected string, got undefined`: invalid/missing email entries in settings/user data.
- `ssh ... port 22 timed out`: wrong IP or SG inbound SSH missing.

## Security Reminders

- Do not commit `.env` or secrets.
- Rotate secrets if they are exposed.
- Keep Mongo internal-only unless explicit external access is required.
- Patch host packages and base images regularly.

## See Also

- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)
