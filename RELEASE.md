# Release Runbook — jarvis-monitor

Point the agent at this file to ship a change end-to-end: **verify → commit → push to
GitHub main → multi-arch Docker build with attestations → push → verify on Docker Hub**.

- **GitHub repo:** `bigsk1/jarvis-monitor` (branch `main`, https remote)
- **Docker Hub repo:** `bigsk1/jarvis-monitor`
- **Working dir:** this repo is a standalone git repo (no nested/parent repo).

---

## 0. Pre-flight: secrets & hygiene (ALWAYS do first)

Never commit or bake secrets into the image. Verify before anything else:

```bash
git status --short
git check-ignore .env && echo ".env ignored OK"      # must print a match
git ls-files | grep -iE 'env' || true                # should ONLY show .env.example
grep -iE 'key|token|secret|pass' .env.example        # must be placeholders only, no real values
```

Rules:
- `.env` MUST stay untracked/ignored. `.env.example` is the only tracked env file and holds
  placeholders only (e.g. `JARVIS_API_KEY=your-secure-api-key-here`).
- If `git status` shows a real `.env`, `*.key`, token, or credential staged → STOP, unstage, fix `.gitignore`.
- Ignore files that must exist:
  - `.gitignore` ignores `.env`, `.env.*` (keeps `!.env.example`), `__pycache__/`, venvs, IDE, logs, `/tmp/`.
  - `.dockerignore` allows only the Dockerfile, requirements and monitor script into the build context.

---

## 1. Verify the code change

- Review the diff: `git diff` (and `git diff --stat`).
- Optional local smoke test (needs Docker socket + env): `python3 monitor.py`.
- Confirm the change matches what the user intended; call out anything risky.

---

## 2. Version bump (keep published tags immutable)

Published Docker tags are treated as immutable — **do not overwrite an existing version tag.**

1. Check what already exists on Docker Hub (use the dockerhub MCP `listRepositoryTags`, or ask).
2. Pick the next semver (e.g. `1.1.1` exists → new build is `1.1.2`).
3. Update BOTH places so they match:
   - `Dockerfile`: `LABEL org.opencontainers.image.version="X.Y.Z"`
   - `AGENTS.md`: the `-t bigsk1/jarvis-monitor:X.Y.Z` line.

```bash
NEW=1.1.3   # Replace with the next unpublished version.
sed -i "s|org.opencontainers.image.version=\"[0-9.]*\"|org.opencontainers.image.version=\"$NEW\"|" Dockerfile
sed -i "s|bigsk1/jarvis-monitor:[0-9.]* |bigsk1/jarvis-monitor:$NEW |" AGENTS.md
grep image.version Dockerfile
```

---

## 3. Commit & push to main

```bash
git add -A
git status                      # final check: no secrets staged
git commit -m "<concise message matching repo style>"
git push origin main
```

Notes:
- The git push uses the repo's https credentials (already configured). If it fails with auth →
  STOP and tell the user to re-auth.
- Match existing commit style (short imperative subject + bulleted body for larger changes).

---

## 4. Build multi-arch image WITH attestations, then push

Use a `docker-container` Buildx builder. Docker Desktop usually provides ARM emulation.
Create the builder once, then inspect it before publishing:

```bash
docker buildx create --name jarvis-monitor-release --driver docker-container --bootstrap
docker buildx inspect jarvis-monitor-release --bootstrap
```

Confirm `linux/amd64` and `linux/arm64` are listed. If ARM support is missing on an amd64
Linux host, register it with `docker run --privileged --rm tonistiigi/binfmt --install arm64`
and recreate the builder before continuing.

Use the Docker Hub login for `bigsk1`. Docker Desktop may store credentials in its credential helper.

Build + push (update `NEW` to the version from step 2):

```bash
NEW=1.1.3
docker buildx build \
  --builder jarvis-monitor-release \
  --platform linux/amd64,linux/arm64 \
  --pull --no-cache \
  --sbom=true \
  --provenance=mode=max \
  -t bigsk1/jarvis-monitor:latest \
  -t bigsk1/jarvis-monitor:$NEW \
  --push \
  .
```

- `--platform linux/amd64,linux/arm64` builds both platforms.
- `--pull --no-cache` refreshes the Python 3.13 base and reruns pip and dependency installation.
- `--sbom=true` records the installed packages in a Software Bill of Materials.
- `--provenance=mode=max` records the build inputs and steps.
- `--push` publishes the image index and its attestations to Docker Hub.

Requests and the Docker SDK use minimum versions and upper major-version bounds in `requirements.txt`.
A clean rebuild resolves the latest compatible releases. Published version tags keep the exact image
and its SBOM available for inspection or rollback.

The build log should show `exporting attestation manifest ...` for each platform and
`pushing manifest for ...:latest` and `...:$NEW`. Those "unknown/unknown" entries on Docker
Hub are the attestation manifests — that's expected and correct.

---

## 5. Verify on Docker Hub

Use the dockerhub MCP `getRepositoryTag` (namespace `bigsk1`, repo `jarvis-monitor`, tag `$NEW`)
and confirm:
- `linux/amd64` and `linux/arm64` images present.
- Each platform has an `unknown/unknown` attestation manifest containing both an SBOM and provenance.
- `latest` and `$NEW` share the same top-level digest (they were pushed together).

CLI alternative:
```bash
docker buildx imagetools inspect bigsk1/jarvis-monitor:$NEW
docker buildx imagetools inspect bigsk1/jarvis-monitor:$NEW --format '{{ json .SBOM }}'
docker buildx imagetools inspect bigsk1/jarvis-monitor:$NEW --format '{{ json .Provenance }}'
docker buildx imagetools inspect bigsk1/jarvis-monitor:latest
```

---

## 6. Cleanup

```bash
docker buildx rm jarvis-monitor-release    # optional: remove the dedicated builder
```

---

## Quick checklist

- [ ] No secrets staged; `.env` ignored, `.env.example` placeholders only
- [ ] Version bumped in `Dockerfile` + `AGENTS.md` (not overwriting an existing tag)
- [ ] Committed + pushed to `main`
- [ ] buildx `docker-container` builder + arm64 QEMU ready
- [ ] Built with `--platform linux/amd64,linux/arm64 --pull --no-cache --sbom=true --provenance=mode=max --push`
- [ ] Tags `latest` + `X.Y.Z` verified on Docker Hub with both arches + attestations
