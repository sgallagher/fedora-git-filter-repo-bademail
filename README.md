# git-filter-repo-email

Batch-rewrite Fedora **dist-git** RPM repository histories to fix malformed author/committer email addresses, then produce mirror repositories suitable for pushing corrected history back upstream.

The tool targets a specific bad pattern in commit metadata: addresses that look like ` <akurtako@redhat.com` (leading space and broken angle-bracket formatting) instead of a valid address such as `akurtako@redhat.com`.

## Prerequisites

- **bash** (the script is generated with [Argbash](https://argbash.dev) for argument parsing)
- **git**
- **git-filter-repo** — the script checks for this at startup and exits with a hint if it is missing:

  ```bash
  dnf install git-filter-repo
  ```

## Usage

```bash
./filter-email.sh [--debug] <package_list>
```

| Argument / option | Description |
|-----------------|-------------|
| `<package_list>` | **Required.** Path to a text file with one Fedora RPM package name per line (e.g. `antlr`, `apache-commons-io`). Empty lines are skipped. |
| `--debug` | Enable `set -x` so every shell command is traced. |
| `-h`, `--help` | Print usage and exit. |

Example:

```bash
./filter-email.sh fedora_list.txt
```

`fedora_list.txt` in this repository is an example list of package names to process.

## What the script does

Processing is **destructive**: `git filter-repo` rewrites every commit it touches (new commit hashes, changed object IDs). The script always works on **fresh clones** from Fedora dist-git so the live upstream repos are not modified until someone explicitly pushes the results.

### High-level flow

```mermaid
flowchart TD
    A[Read package names from list file] --> B{For each package}
    B --> C[Clone dist-git from src.fedoraproject.org]
    C --> D[git filter-repo with email-callback]
    D --> E[Re-fetch origin and archive remote refs]
    E --> F[git clone --mirror full → bare output]
```

### Output layout

All artifacts are written under `output/` next to the script (the directory is created if missing):

| Path | Description |
|------|-------------|
| `output/full/<package>/` | Normal working clone after history rewrite. Contains the filtered branch history and archived remote refs (see below). |
| `output/bare/<package>/` | **Mirror** clone of the full repo (`git clone --mirror`). Used as a push-oriented bare repo that still includes `refs/archive/`. |

`output/` is listed in `.gitignore` and is not meant to be committed.

### Per-package steps (`process_package`)

For each non-empty package name:

1. **Clone dist-git**  
   `git clone --origin origin https://src.fedoraproject.org/rpms/<package>.git`  
   The clone is created under `output/full/` (the script `pushd`s into that directory before cloning, so the repo ends up at `output/full/<package>/`).

2. **Rewrite history with `git filter-repo`**  
   Runs inside the clone:

   ```bash
   git filter-repo --email-callback \
     'return email.replace(b" <akurtako@redhat.com", b"akurtako@redhat.com")'
   ```

   - **`--email-callback`** supplies a Python snippet invoked for each author/committer email byte string in history.
   - The callback replaces the malformed substring ` <akurtako@redhat.com` with `akurtako@redhat.com`.
   - Any commit whose metadata used the bad form gets new hashes; branches that contained those commits are updated accordingly.
   - **`git filter-repo` removes the `origin` remote** as part of its safety cleanup; the next step restores upstream refs.

3. **Archive upstream remote refs (`re_add_remote_refs`)**  
   Because filter-repo drops `origin`, the script:

   - Re-adds `origin` pointing at the same dist-git URL
   - Runs `git remote update origin` to fetch current remote-tracking branches
   - For each `refs/remotes/origin/*` ref, creates  
     `refs/archive/bademail/<same-ref-path>`  
     pointing at the **pre-rewrite** remote tip (the ref name on the server, e.g. `f40`, `rawhide`, `main`)
   - Removes `origin` again so a later mirror clone does not duplicate remote-tracking refs as ordinary branches

   Archived refs preserve the **original** remote branch tips under a namespace (`refs/archive/bademail/...`) for comparison or recovery, while the rewritten refs remain on `refs/heads/...` (and similar) inside the filtered clone.

4. **Produce a mirror repository**  
   ```bash
   git clone --mirror output/full/<package> output/bare/<package>
   ```  
   A mirror includes all refs (including `refs/archive/bademail/*`) and is the typical shape for `git push --mirror` or force-updating a hosting bare repo.

### Main driver loop

After validating that `git filter-repo` is available:

1. Read every line from `<package_list>` into a bash array.
2. `pushd` to `output/full/`.
3. For each package, call `process_package`.
4. `popd`.

The script uses `set -e` so any failing command aborts the run (unless debug tracing is the only change).

## Important behaviors and caveats

- **Scope of the email fix** — Only the exact replacement in the `--email-callback` is applied. Other malformed addresses or variants of the same problem are not changed unless they match ` <akurtako@redhat.com` byte-for-byte.
- **Not a live dist-git mutation** — Clones are local under `output/`. Updating Fedora’s canonical repos requires a separate, deliberate push/PR process with appropriate permissions and coordination.
- **History rewrite side effects** — All rewritten commits get new SHAs; anyone with old clones must reset or re-clone. Filter-repo may leave metadata under `.git/filter-repo/` in the full clone (e.g. `commit-map`, `changed-refs`) documenting what changed.
- **Argbash boilerplate** — Lines at the top and bottom of `filter-email.sh` marked as generated by Argbash handle CLI parsing only; custom logic lives between the `PLACE YOUR CODE HERE` markers.

## Example package list format

`fedora_list.txt`:

```text
ant-contrib
antlr
apache-commons-cli
...
```

One package name per line, matching the dist-git repository name under `https://src.fedoraproject.org/rpms/<name>.git`.

## Related files

| File | Role |
|------|------|
| `filter-email.sh` | Main batch processing script |
| `fedora_list.txt` | Example input list of RPM packages |
| `.gitignore` | Ignores generated `output/` trees |
