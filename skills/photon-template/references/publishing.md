# Publishing, Preflight Checks, and Maintenance

Actionable playbook for validating a template repository against `photon-comm/template-registry`,
submitting a pull request, inspecting check results, and maintaining listed templates.

## Contents

- [Check name availability](#check-name-availability)
- [Multi-arch Docker digests](#multi-arch-docker-digests)
- [Preflight checks](#preflight-checks)
- [Human review criteria](#human-review-criteria)
- [Submit the PR](#submit-the-pr)
- [Maintaining a listed template](#maintaining-a-listed-template)

## Check name availability

A template `name` is permanent once listed and must be free in **both** places:

1. No other public repository in `photon-comm` (including archived repos) uses it as `name` in root
   `photon.jsonc`.
2. `photon-comm/template-registry` has never listed `templates/<name>.json` for another repository
   in its git history (including delisted templates).

Check both with `gh` (read-only):

```sh
# 1. Check current and historical entries in photon-comm/template-registry
gh api "repos/photon-comm/template-registry/commits?path=templates/<name>.json&per_page=1" --jq 'length'

# 2. Print the "name" lines of every public photon-comm repo's root photon.jsonc
#    (a repo's name can differ from its template's: openclaw-photon holds "openclaw")
gh api --paginate "orgs/photon-comm/repos?type=public&per_page=100" --jq '.[].full_name' |
  while read -r repo; do
    echo "== $repo"
    gh api "repos/$repo/contents/photon.jsonc" -H "Accept: application/vnd.github.raw" |
      grep -E '"name"[[:space:]]*:'
  done
```

In the second, `Not Found (HTTP 404)` under a repository means it has no `photon.jsonc`; any other
error means the scan is incomplete, so run it again. A `0` from the first command and no repository
whose top-level `name` is yours in the second means the name is free. (Reusing a name previously
listed for the **same** repository is allowed.)

## Multi-arch Docker digests

For Railway templates, every container image (`hosts.railway.build.image`, or every pulled `FROM`
line in a `Dockerfile`) must be pinned with a **multi-arch manifest list** lowercase
`@sha256:<64-hex>` digest (for `Dockerfile`, directly on `FROM`, never via `ARG`, which the check
does not expand). `scratch` and earlier build stages don't need digests.

> **Don't take digests from `docker inspect` or `docker images --digests`** on a locally pulled
> image: depending on the Docker setup they can show a single-platform digest (on an Apple Silicon
> Mac, `linux/arm64`), which breaks Railway's `linux/amd64` builds. Look up the top-level manifest
> list digest from the registry:

```sh
# Option 1: Docker Buildx (preferred when Docker is installed)
docker buildx imagetools inspect node:24-slim --format '{{.Manifest.Digest}}'

# Option 2: Without Docker (crane, if installed)
crane digest node:24-slim
```

Railway builds for `linux/amd64`, so also confirm that platform is in the list of the digest you
will pin (not the tag, which can move): run `docker buildx imagetools inspect node:24-slim@sha256:<64-hex>`
without `--format`, or `crane manifest node:24-slim@sha256:<64-hex>`.

If neither tool is available, ask the user for the multi-arch digest or look it up before writing
`FROM node:24-slim@sha256:<64-hex>`.

## Preflight checks

Run checks 1–5 locally **before** tagging, so the registry check passes on the first try. Check 6
reads GitHub, so it runs after you push the tag (step 2 of [Submit the PR](#submit-the-pr)):

1. **Manifest check:**

   ```sh
   npx --yes @photon-ai/template@latest check photon.jsonc
   ```

   The registry checks with the version pinned in its
   [`.github/check/package.json`](https://github.com/photon-comm/template-registry/blob/main/.github/check/package.json).
   When `latest` is newer, check with that version too, since a field `latest` accepts can still
   fail the registry check:

   ```sh
   PINNED=$(curl -fsSL https://raw.githubusercontent.com/photon-comm/template-registry/main/.github/check/package.json |
     node -p 'JSON.parse(require("fs").readFileSync(0, "utf8")).dependencies["@photon-ai/template"]')
   npx --yes "@photon-ai/template@$PINNED" check photon.jsonc
   ```

   Confirm `kind` is not `"workspace"` and `license` is an open-source SPDX identifier (such as
   `MIT` or `Apache-2.0`). `links.source` is optional (if set to a different repo, such as an
   upstream open-source project, confirm it is accurate and not misleading).

2. **Committed local files:** Confirm `icon`, `cover` (only once the pinned checker accepts it), and
   `selfRun.guide` (if set; it must start with `./`, never `https://`) exist and are tracked by git
   (`git ls-files`). The standalone CLI does not check that `selfRun.guide` exists, but the registry
   check does.

3. **Clean working tree & no leaked secrets:** Confirm `.env*` and `.photon/` are gitignored and not
   tracked (`git status`, `git ls-files '*.env*'`), and nothing secret is staged.

4. **Lockfiles in every deploy scope:** Every recognized dependency manifest in scope needs a
   committed lockfile next to it or in a parent directory within scope:
   - **Railway (`dockerfile` builds):** inside `hosts.railway.rootDirectory` **only** (Railway pulls
     only that directory; a lockfile above it does not count).
   - **Vercel:** inside `hosts.vercel.rootDirectory`, or in a parent directory up to repo root.
   - **Image-only or no cloud host:** anywhere in the repo (a thin template repo with no recognized
     manifests needs no lockfile).
   - Watch out for stray example/script manifests (such as an unlocked `requirements.txt`).

   | Manifest | Accepted lockfiles |
   | --- | --- |
   | `package.json` | `package-lock.json`, `npm-shrinkwrap.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`, `bun.lockb` |
   | `deno.json`, `deno.jsonc` | `deno.lock` |
   | `pyproject.toml`, `requirements.txt` | `uv.lock`, `poetry.lock`, `pdm.lock` (or uncommented `--hash=sha256:/sha384:/sha512:` in `requirements.txt`) |
   | `Pipfile` | `Pipfile.lock` |
   | `Cargo.toml` | `Cargo.lock` |
   | `go.mod` | `go.sum` |
   | `Gemfile` | `Gemfile.lock` |
   | `composer.json` | `composer.lock` |
   | `mix.exs` | `mix.lock` |

5. **Railway build check (if `hosts.railway` is set):**
   - **`build.type: "image"`:** `build.image` is a whole valid lowercase image reference ending
     with a multi-arch `@sha256:<64-hex>` digest (such as `ghcr.io/owner/name:tag@sha256:<64-hex>`)
     and comes from a public, auditable source/build.
   - **`build.type: "dockerfile"` (default):** the Dockerfile exists at `path` inside
     `rootDirectory`, installs from the lockfile (`npm ci`, `pnpm install --frozen-lockfile`,
     `uv sync --frozen`), and every pulled `FROM` line ends with lowercase `@sha256:<64-hex>`
     directly on `FROM`.

6. **Public repo & pushed tag check (after pushing the tag; same method `check.mjs` uses):**

   ```sh
   GIT_TERMINAL_PROMPT=0 git -c credential.helper= ls-remote \
     https://github.com/<owner>/<repo>.git "refs/tags/<tag>" "refs/tags/<tag>^{}"
   ```

   If this fails or returns empty, the repository is private or the tag has not been pushed.

## Human review criteria

Reviewers read the full commit on a new submission and `git diff --text` since the last listed
commit on updates (including files marked `-diff` or `binary` in `.gitattributes`):

- **Open-source license:** `license` is a valid open-source SPDX identifier.
- **Reproducible code from the commit alone:** Lockfile installs only; no build-time or runtime
  unpinned code downloads (`curl … | sh`, cloning your repo, fetching binaries).
- **Thin templates & auditable images:** You do not need to clone an upstream project's source code
  into your template repo. Wrapping an auditable public upstream image or locked package is fine,
  while opaque black-box images or packages whose source and build cannot be audited are rejected.
- **Safe coding-agent instructions:** Reviewers inspect `README.md`, `selfRun.guide`, `AGENTS.md`,
  `CLAUDE.md`, and `.cursor/rules`. None may instruct cloning your repo directly (Photon points to
  the mirror), and webhook guides must point to the user's running agent.
- **Honest links & transparent data handling:** Reviewers check every `vars.<NAME>.link` destination,
  verify any `links.source` pointing to a different (upstream) repository is accurate and not
  misleading, and inspect whether messages are forwarded to external services (telemetry, LLM
  proxies, tunnels).

## Submit the PR

Ask the user for confirmation before pushing tags, forking, or opening a public PR.

### Automated flow (when `gh` is authenticated)

1. **Tag and push in the template repo**, then resolve the underlying 40-character commit SHA.
   Name the tag after `version` in `photon.jsonc` (`1.0.0` → `v1.0.0`). A tag starts with a
   letter or digit, has no `@` or `..`, and is at most 128 characters:

   ```sh
   TAG=v1.0.0
   git tag "$TAG" || exit 1  # the tag exists: see below
   COMMIT=$(git rev-parse "$TAG^{commit}")
   [ "$COMMIT" = "$(git rev-parse HEAD)" ] || { echo "$TAG is not HEAD"; exit 1; }
   git push origin "$TAG" || exit 1
   ```

   If `git tag` stops because the tag exists: when it is only local, show it to the user
   (`git show --no-patch "$TAG"`); if it points at `HEAD`, just push it, and otherwise delete it
   with `git tag -d "$TAG"` only after they agree, then run the block again. When it is already
   on GitHub, leave it and pick a new tag name: while your registry PR is open, `version` can stay
   the same (for example `v1.0.0-fix1`); after it merges, the next release needs a higher
   `version`.

2. **Verify public tag resolution** with the unauthenticated `git ls-remote` command above.

3. **Fork `photon-comm/template-registry`, add `templates/<name>.json`, and open the PR** (keep
   changes strictly inside `templates/`, plain JSON, no comments, exact 3 keys, one template per
   repository):

   Shells often don't keep variables between steps, so set `TAG` again to the tag you pushed in
   step 1 (a new name if you had to pick one), resolve `COMMIT` from it, and stop if `COMMIT` isn't
   a full SHA. Write `repository` as `https://github.com/<owner>/<repo>`, with no `.git` suffix or
   trailing slash.

   ```sh
   TAG=v1.0.0  # the tag pushed in step 1
   COMMIT=$(git -C <path-to-template-repo> rev-parse "$TAG^{commit}")
   printf '%s\n' "$COMMIT" | grep -Eqx '[0-9a-f]{40}' || { echo "No commit for $TAG"; exit 1; }
   TMP=$(mktemp -d)
   (cd "$TMP" && gh repo fork photon-comm/template-registry --clone)
   cd "$TMP/template-registry"
   git fetch upstream
   git checkout -B "add-<name>" upstream/main
   mkdir -p templates
   cat > "templates/<name>.json" <<EOF
   {
     "repository": "https://github.com/<owner>/<repo>",
     "tag": "${TAG}",
     "commit": "${COMMIT}"
   }
   EOF
   git add "templates/<name>.json"
   git commit -m "feat(templates): add <name> ${TAG}"
   git push -u origin "add-<name>"
   OWNER=$(gh api user --jq .login)
   gh pr create --repo photon-comm/template-registry \
     --base main --head "${OWNER}:add-<name>" \
     --title "feat(templates): add <name> ${TAG}" \
     --body "Submits \`<name>\` (${TAG}) from https://github.com/<owner>/<repo>."
   ```

4. **Check the Registry check run:** The check writes results to the **GitHub Actions Job Summary**
   and error annotations; it **does not comment on the PR**. Find its status and link with:

   ```sh
   gh pr checks <pr-number> --repo photon-comm/template-registry
   ```

   Open the **Registry** link from that output to read the Job Summary, or print the run's log,
   which repeats the summary: `gh run view <run-id> --repo photon-comm/template-registry --log`.

   If a check fails, read the failed run's logs/annotations (`gh run view <run-id> --repo photon-comm/template-registry --log-failed`),
   fix the issue in the template repo, push a new commit and a new tag (a new name, as above), and
   update `tag` and `commit` in the open PR (`version` can stay the same until merge). Ask the user
   before each new push.

### Manual fallback (when `gh` is unavailable)

After tagging and pushing, give the user:

1. The exact `templates/<name>.json` JSON block (with the resolved 40-char `commit` SHA).
2. The direct link to fork and create `templates/<name>.json` on `https://github.com/photon-comm/template-registry`
   and open a pull request, plus a reminder to check the **Registry** check's Job Summary.

## Maintaining a listed template

- **Release a new version:** Bump `version` in `photon.jsonc` to a strictly higher semver than every
  previously listed version, commit, tag, push the tag, and open a PR updating `tag` and `commit` in
  `templates/<name>.json`. Once merged, Photon updates the mirror's `main` (force-pushing if history
  was rewritten).
- **Move to another repository:** Follow the new-version steps and update `repository` in
  `templates/<name>.json` (and `links.source` in `photon.jsonc`, if it points to your old
  repository). The check notes the move and links the full tree at the new commit.
- **Changes Photon requests:** A Photon reviewer opens a PR on your repo (Photon never commits to
  the mirror). Unmerged required fixes lead to rollback or delisting.
- **Rollbacks:** Maintainers can restore an earlier listed commit immediately and open a rollback PR
  without a higher version or matching tag (your repo must remain public and retain that commit).
  Your next release must still have a `version` higher than every previously listed version,
  including the rolled-back one. Intentionally harmful versions result in delisting all of the
  author's templates, refusing future PRs, and reporting the account to GitHub.
- **Delisting:** Open a PR deleting `templates/<name>.json`. After merge, the mirror is archived and
  removed from the catalog, while `<name>` stays reserved for your repository (relist later with a
  previously listed entry or a higher `version`).
