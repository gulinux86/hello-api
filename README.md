# hello-api

[Português](README.pt.md) · English

The smallest service that goes through the whole platform, and the starting point for
new ones:

```
push to main ─▶ ci-templates service-release: build ▶ test ▶ scan ▶ push to ECR apps/hello-api
             ─▶ pull request in app-gitops pinning the digest (apps/hello-api/values.yaml)
             ─▶ merge ─▶ Argo CD deploys it in app-hello-api, behind the gateway at /hello
```

| Endpoint | |
|---|---|
| `GET /` | `{"service":"hello-api","message":"…","pod":"<pod name>"}` |
| `GET /healthz` | 200 while the process is alive — liveness |
| `GET /readyz` | 200 while serving, 503 once shutting down — readiness |

On SIGTERM it reports not-ready, finishes in-flight requests within 15s and exits.

Released first on 2026-11-27, onboarded by app-gitops#7 and platform-gitops#27.

## What the platform expects of a service

- **Listens on 8080**, the service chart's default port.
- **`/healthz` and `/readyz`**, the chart's default probe paths.
- **A numeric non-root user** (`USER 65532`): the platform runs pods with
  `runAsNonRoot`, which cannot verify a user given by name.
- **A read-only root filesystem**: write only to directories declared in the values
  file's `writableDirs`.
- **No HIGH or CRITICAL vulnerability with a fix available**: the release scan fails
  before anything is pushed. Keep the Go toolchain on a supported minor.

## Releasing

Nothing to run by hand. `.github/workflows/release.yml` calls ci-templates'
`service-release`; a pull request here builds and scans, a push to `main` also pushes
the image and opens the app-gitops pull request. Its secrets:

| Secret | |
|---|---|
| `ECR_PUSH_ROLE_ARN` | eks-terraform bootstrap, output `ecr_push_role_arn` |
| `GITOPS_APP_CLIENT_ID` | the `gulinux86-service-release` GitHub App |
| `GITOPS_APP_PRIVATE_KEY` | that App's private key |

The platform side is in two other repositories: `apps/hello-api/values.yaml` in
app-gitops (how it runs) and `tenants/registry/hello-api.yaml` in platform-gitops (its
namespace and Application).

## Locally

```bash
docker build -t hello-api . && docker run --rm -p 8080:8080 hello-api
curl localhost:8080/
```
