# Deployment
How the [portfolio panel](../README.md) is released and run.

Vercel serves production from `main`. A Docker image on the Kubernetes cluster, behind the Cloudflare tunnel, is the fallback. Switching between them is a manual DNS change.

## 1. Google Cloud OAuth client
In Google Cloud Console → APIs & Services → Credentials, create an **OAuth client ID** of type **Web application**:
- Authorized JavaScript origins: `https://panel.figueroa-sanchez.com` and `http://localhost:3001` (local development).
- No redirect URIs are needed: the panel uses the Google Identity Services button, which returns the ID token to the page.

Copy the client ID: it is `GOOGLE_CLIENT_ID` here and `google_client_id` in the API.

## 2. API properties and CORS origin (SQL)
Run against the API database before the first sign-in:
```sql
INSERT INTO property (key, value) VALUES
  ('google_client_id', '<client id>.apps.googleusercontent.com'),
  ('admin_google_email', '<owner Google email>')
ON CONFLICT (key) DO UPDATE SET value = EXCLUDED.value, updated_at = now();

INSERT INTO cors_origin (origin, enabled) VALUES ('https://panel.figueroa-sanchez.com', true)
ON CONFLICT (origin) DO UPDATE SET enabled = true, updated_at = now();
```
For local development, insert `http://localhost:3001` into the **local** `cors_origin` table only.

## 3. Vercel project
1. Import the `portfolio-panel` repository in Vercel (framework preset: Next.js). The Git integration deploys every push to `main` to production; `output: 'standalone'` is ignored there.
2. Set the environment variables `API_URL` (`https://api.figueroa-sanchez.com`) and `GOOGLE_CLIENT_ID` for Production.
3. Add the domain `panel.figueroa-sanchez.com` and point the `panel` DNS record to Vercel as it indicates.

Preview deployments build, but sign-in fails there because their origins are authorized neither in Google nor in `cors_origin`.

## 4. DNS failover
If Vercel is down, switch the `panel` DNS record in Cloudflare from Vercel to the Cloudflare tunnel route that serves `deployment/panel`. Switch it back when Vercel recovers. The origin stays `https://panel.figueroa-sanchez.com`, so Google sign-in and CORS keep working without changes.

## 5. Cluster objects
`release.yaml` updates an existing deployment, so create these once in the `portfolio` namespace:
- `deployment/panel` with a container named `panel` running `<DOCKERHUB_ORGANIZATION>/<DOCKER_IMAGE>` on port 3000 (the image runs as `node` and has a health check on `/login`).
- A `Service` for port 3000 and the ingress (Traefik) host `panel.figueroa-sanchez.com`.
- The Cloudflare tunnel route for that host (used only while DNS points to the tunnel).

The image has no shell and no BusyBox: it starts `node server.js` directly, and its Docker health check runs `node` to fetch `/login`. Liveness and readiness probes must therefore be `httpGet` (or `tcpSocket`), never `exec` with a shell, and `command`/`args` must not call one. To debug a running pod, attach an ephemeral container that shares its processes:
```bash
kubectl debug -it <pod> --image=busybox --target=panel -n portfolio
```

The Docker Hub repository, the GitHub variables `DOCKERHUB_ORGANIZATION`, `DOCKERHUB_USERNAME`, `DOCKER_IMAGE` and `GOOGLE_CLIENT_ID`, the Actions secrets `DOCKERHUB_TOKEN`, `API_URL`, `SONAR_TOKEN` and `TWINGATE_SERVICE_KEY`, and the `production` environment with the secret `KUBE_CONFIG` must exist too. The SonarQube Cloud project `w0rkspace_portfolio-panel` (`sonar-project.properties`) must exist with automatic analysis disabled.

To build and run the image locally:
```bash
docker build --build-arg API_URL=https://api.figueroa-sanchez.com --build-arg GOOGLE_CLIENT_ID=<client id> -t panel .
docker run -p 3000:3000 panel
```

## CI/CD
- **Testing** (`.github/workflows/testing.yaml`): lint, unit tests and build on pull requests to `main`.
- **Security** (`.github/workflows/security.yaml`): on pull requests to `main`, daily and on demand. Each job reports to Security > Code scanning and fails only on critical or high findings:
  - **SAST (CodeQL)**: `security-extended` for `javascript-typescript` and `actions`.
  - **SAST (SonarQube Cloud)**: tests with coverage and the Quality Gate.
  - **SCA (OSV-Scanner)**: every dependency in `pnpm-lock.yaml`. To accept a vulnerability, add an `osv-scanner.toml` with a reason and an `effectiveUntil` date.
  - **SCA (Dependency Review)**: only on PRs, blocks a dependency added or updated with a high or critical advisory.
  - **Image Analysis (Docker Scout)**: the image built from the PR (amd64), the published `:latest` (daily) or the exact image a release publishes (every platform). VEX statements, when needed, go in `.github/vex` to mark CVEs that do not affect the image.
- **Release** (`.github/workflows/release.yaml`): on push to `main`, builds the multi-platform image (`linux/amd64`, `linux/arm64`) and pushes it only as `sha-<commit>`, scans it with the Security workflow, tags it with the `package.json` version and `latest` (stopping if that version is already published for another image) and rolls the scanned digest out to `deployment/panel` through the `production` environment.
- **Vercel**: deploys `main` to production through its Git integration.

## Local sign-in and cookies
On the dev server the session cookie is not `Secure`, because Safari refuses `Secure` cookies on `http://localhost`. Every production build sends it as `Secure`, so testing one locally in Safari needs HTTPS.
