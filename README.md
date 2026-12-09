# Fanya GitHub Actions

Actions for deploying to [Fanya](https://fanya.cloud) from GitHub Actions.

## `certificate`

Gets a short-lived Fanya client certificate for the job, with no stored secrets, and points the Docker CLI at a
Fanya namespace.

The action asks GitHub for the job's OIDC token, creates a private key and a certificate signing request on the
runner, and trades the token and the CSR for a certificate at a GitHub Actions identity provider of your tenant.
Fanya checks the token and the provider's access rules, then issues a certificate valid for three hours to a CI user
for the token's `sub` claim. The private key never leaves the runner.

Afterwards `DOCKER_HOST`, `DOCKER_TLS_VERIFY` and `DOCKER_CERT_PATH` are set for the rest of the job, so `docker`
and `docker compose` talk to the namespace.

It is a composite action rather than a reusable workflow: it runs inside your job, so the certificate is there for
your next steps, and the token's `job_workflow_ref` claim still names your own workflow file, which the provider's
access rules can pin.

### Usage

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@<full commit sha>  # v4

      - uses: fanya-cloud/github-actions/certificate@<full commit sha>  # v1
        with:
          tenant: ${{ vars.FANYA_TENANT }}
          namespace: ${{ vars.FANYA_NAMESPACE }}
          provider: ${{ vars.FANYA_PROVIDER }}

      - run: docker compose up -d
```

To push images to the namespace's container registry as well:

```yaml
      - id: fanya
        uses: fanya-cloud/github-actions/certificate@<full commit sha>  # v1
        with:
          tenant: ${{ vars.FANYA_TENANT }}
          namespace: ${{ vars.FANYA_NAMESPACE }}
          provider: ${{ vars.FANYA_PROVIDER }}
          registry: true

      - run: |
          docker build -t ${{ steps.fanya.outputs.registry-host }}/app:${{ github.sha }} .
          docker push ${{ steps.fanya.outputs.registry-host }}/app:${{ github.sha }}
```

`registry: true` puts the certificate where dockerd looks for the registry's client certificates
(`/etc/docker/certs.d/<registry host>/`), which needs `sudo`, as on GitHub's hosted runners.

When later steps need the runner's own Docker, e.g. to pull an image from elsewhere and push it to Fanya's registry,
set `docker-env: false` and point only the deploy step at Fanya:

```yaml
      - id: fanya
        uses: fanya-cloud/github-actions/certificate@<full commit sha>  # v1
        with:
          tenant: ${{ vars.FANYA_TENANT }}
          namespace: ${{ vars.FANYA_NAMESPACE }}
          provider: ${{ vars.FANYA_PROVIDER }}
          registry: true
          docker-env: false

      - run: |
          docker pull ghcr.io/my-org/app:${{ github.sha }}
          docker tag ghcr.io/my-org/app:${{ github.sha }} ${{ steps.fanya.outputs.registry-host }}/app:${{ github.sha }}
          docker push ${{ steps.fanya.outputs.registry-host }}/app:${{ github.sha }}

      - env:
          DOCKER_HOST: ${{ steps.fanya.outputs.docker-host }}
          DOCKER_TLS_VERIFY: "1"
          DOCKER_CERT_PATH: ${{ steps.fanya.outputs.cert-path }}
        run: docker stack deploy -c compose.yaml app
```

The job needs `permissions: id-token: write`. Grant it on the deploy job only, not the whole workflow. Pin the action
to a full commit SHA, like any third-party action.

### Inputs

| Input            | Required | Default                          | Description                                                                 |
|------------------|----------|----------------------------------|-----------------------------------------------------------------------------|
| `tenant`         | yes      |                                  | The tenant's slug.                                                          |
| `namespace`      | yes      |                                  | The slug of the namespace to deploy to.                                     |
| `pool`           | no       | `deployers`                      | The slug of the user pool that holds the identity provider.                 |
| `provider`       | no       | `github_actions`                 | The slug of the GitHub Actions identity provider.                           |
| `pool-namespace` | no       | the `namespace` input            | The slug of the namespace the pool belongs to, if it is inherited.          |
| `root-domain`    | no       | `fanya.cloud`                    | The domain Fanya runs under.                                                |
| `audience`       | no       | `https://<tenant>.<root-domain>` | The audience of the OIDC token: the provider's client ID.                   |
| `registry`       | no       | `false`                          | `true` to install the certificate for the namespace's container registry.   |
| `docker-env`     | no       | `true`                           | `false` to leave `DOCKER_HOST` & co. unset; use the outputs instead.        |

### Outputs

| Output          | Description                                                                   |
|-----------------|-------------------------------------------------------------------------------|
| `cert-path`     | The directory with `key.pem`, `cert.pem` and `ca.pem` (`DOCKER_CERT_PATH`).   |
| `username`      | The Fanya CI user the certificate was issued to.                              |
| `docker-host`   | The namespace's Docker API, `tcp://dkr-<tenant>-<namespace>.<root-domain>:443` (`DOCKER_HOST`). |
| `registry-host` | The namespace's container registry, `cr-<tenant>-<namespace>.<root-domain>`.  |

### Finding the slugs

The inputs are slugs: the short names Fanya uses in URLs, not the display names you see in headings. A pool called
"Deployers" has the slug `deployers`, while a provider called "GitHub Actions" gets one like `github-actions-x7k2`,
with a random suffix. All of them can be read off the console's URLs.

- **`tenant`**: the first label of the console's hostname. In `https://acme.fanya.cloud/ui/web/-/` the tenant is
  `acme`.
- **`namespace`**: the part between `/ui/` and `/-/` in the console's URLs, for the namespace you deploy to. In
  `https://acme.fanya.cloud/ui/web/-/` the namespace is `web`.
- **`pool`**: go to *Identity → User pools*. The *Slug* column has it, and so does the pool's URL:
  `…/identity/user-pools/<pool>/`.
- **`pool-namespace`**: only needed when the pool isn't the namespace's own. If the pool shows a *From &lt;namespace&gt;*
  badge in the list, it belongs to that (parent) namespace: open it, and use the namespace slug in its URL,
  `/ui/<pool-namespace>/-/identity/user-pools/<pool>/`.
- **`provider`**: open the pool and then the GitHub Actions provider. Its slug is the last part of the URL,
  `…/identity-providers/<provider>/`. Fanya adds a random suffix to a provider's slug, so copy it from there.
- **`audience`**: only needed when the provider's *Audience* (its client ID) isn't `https://<tenant>.fanya.cloud`.

The provider's page also shows the *Certificate endpoint* the action calls, with all of them in it:

```
https://<tenant>.<root-domain>/auth/<pool-namespace>/-/<pool>/<provider>/auth_sign_csr
```

and a ready-to-paste `uses:` step for the provider.

### Storing them as variables

None of the inputs are secret. Keep them as repository (or environment) variables:

```sh
gh variable set FANYA_TENANT --body acme
gh variable set FANYA_NAMESPACE --body web
gh variable set FANYA_PROVIDER --body github-actions-x7k2
# With --env production to set them on the environment instead.
```

### Troubleshooting

- **No OIDC token available**: the job is missing `permissions: id-token: write`. Workflows triggered from a fork's
  pull request never get one.
- **HTTP 401**: the token is invalid, expired, or for another audience. The `audience` must equal the provider's
  client ID.
- **HTTP 403**: the token doesn't pass every access rule of the provider, or the provider has no `equals` rule on
  `repository_id`, `repository_owner_id`, `repository` or `repository_owner`. The provider's page shows its rules.
- **HTTP 404**: there is no GitHub Actions provider at that address. Check `pool`, `provider` and `pool-namespace`
  (see [Finding the slugs](#finding-the-slugs)).
- The certificate is valid for three hours. Get a new one in every run.

To test against a development installation, set `root-domain`, e.g. `local-dev.fanya.cloud`.
