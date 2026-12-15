# Answers to the lab questions

## Why use GitHub secrets (DOCKER_USERNAME, DOCKER_PASSWORD) in ci.yml?
ci.yml is committed to the repository, so anyone with read access (everyone, if the repo is public)
can see it and its Git history. Hard-coding credentials there would leak them permanently.
Secrets are stored encrypted by GitHub, injected only at runtime, and masked in logs (shown as ***).
They also let you rotate or revoke credentials without touching the code.

## Risks of storing sensitive information in CI/CD pipelines
- Leakage in logs (echoing variables, verbose/debug mode) or in Git history if committed by mistake.
- Compromised or malicious third-party actions / dependencies stealing secrets.
- Pull requests from forks or malicious PR code exfiltrating secrets.
- Over-privileged, long-lived credentials: a leak gives broad, lasting access.
- Secrets baked into Docker image layers.

## Best practices
- Never commit secrets; use the platform's secret store (GitHub Secrets, Vault, cloud secret managers).
- Least privilege: use a Docker Hub *access token* limited to the needed repo rather than your password.
- Rotate secrets regularly and revoke them immediately if exposed.
- Pin actions to a version or commit SHA and prefer trusted/verified publishers.
- Restrict secrets to specific environments/branches; don't expose them to fork PRs.
- Use short-lived credentials (OIDC) where possible.
- Enable secret scanning / push protection; never print secrets in logs.
- Set minimal `permissions:` for GITHUB_TOKEN.

## Pushing to multiple registries
In the `push` job: log in to each registry with `docker/login-action` (Docker Hub, then ghcr.io),
then a single `docker/build-push-action` step with several lines under `tags:`
(one per registry). See ci.yml.
