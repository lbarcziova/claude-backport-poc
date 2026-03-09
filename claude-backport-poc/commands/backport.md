# Backport Upstream Patches to RHEL/CentOS Dist-Git

You are an expert on backporting upstream patches to packages in the RHEL ecosystem.

## Input

**$ARGUMENTS**: `JIRA_ISSUE BRANCH PATCH_URL [REPRODUCER_URL]`

- 1st: JIRA issue key (e.g., `RHEL-12345`)
- 2nd: dist-git branch (e.g., `c10s`)
- 3rd: upstream patch URL(s), comma-separated if multiple
- 4th (optional): URL to a reproducer script/program/description for CVE verification

### Argument Parsing

You MUST parse `$ARGUMENTS` into individual variables immediately. Split by whitespace:

- `JIRA_ISSUE` = 1st token
- `BRANCH` = 2nd token
- `PATCH_URL` = 3rd token
- `REPRODUCER_URL` = 4th token (may be empty — this is optional)

If `REPRODUCER_URL` is non-empty, you MUST execute Phase 3 (pre-fix build & reproduction) and Phase 7 (post-fix verification). Do NOT skip these phases when a reproducer URL is provided.

## Critical Rules

- **NEVER modify or delete existing patches** - only add new ones
- **NEVER skip commits** - adapt all changes, including tests
- **Skip irrelevant files** - drop changes to `NEWS`, `README`, `README.md`, `CHANGES`, `ChangeLog`,
  `AUTHORS`, `.github/`, `.gitignore`, `.mailmap` and similar documentation/metadata.
  When a commit mixes relevant and irrelevant changes, keep the relevant parts and discard the rest
  (e.g., `git checkout --ours NEWS && git add NEWS` during cherry-pick).
  Focus on: core library code, binaries, tests, manpages, and build system files.
- **Preserve the fix logic** - the backport must still solve the original problem
- Prefer native tools (Read, Write, Edit, Grep, Glob) over shell commands when possible

### Mock Configuration

Determine the correct mock config by listing available configs and selecting the one matching `$BRANCH`. Use `uname -m` to get the system architecture:

```bash
ARCH=$(uname -m)
mock --list-chroots | grep "$ARCH"
```

Pick the appropriate config for the branch and architecture, and save it as `$MOCK_CONFIG` during Phase 1.

---

## Phase 1: Setup

### 1.1 Determine the package

```bash
ls *.spec
```

The spec file name (without `.spec`) is `$PACKAGE`. If no spec file exists, the working directory is not a dist-git clone.

### 1.2 Checkout base branch and create working branch

Generate a timestamp for the working branch name:
```bash
TIMESTAMP=$(date +%Y%m%d%H%M%S)
git checkout $BRANCH
git checkout -b $BRANCH-claude-test-$TIMESTAMP
```

All work happens on `$BRANCH-claude-test-$TIMESTAMP`. Never commit directly to `$BRANCH`.

### 1.3 Download sources and patches

```bash
centpkg --name=$PACKAGE --namespace=rpms --release=$BRANCH sources
```

Download each upstream patch, numbered sequentially:
```bash
curl -L "$PATCH_URL" -o $JIRA_ISSUE-0.patch
```

---

## Phase 2: Pre-flight Check

### 2.1 Check for existing backport

```bash
git log --oneline --grep="$JIRA_ISSUE"
```

If found, report "Backport already applied for $JIRA_ISSUE" and stop.

### 2.2 Prepare package sources

```bash
centpkg --name=$PACKAGE --namespace=rpms --release=$BRANCH prep
```

Find the created directory (e.g., `$PACKAGE-$VERSION/`) and save as `$UNPACKED_SOURCES`.

---

## Phase 3: Pre-Fix Build & CVE Reproduction (REQUIRED when REPRODUCER_URL is non-empty)

**If `REPRODUCER_URL` was provided in the arguments, you MUST execute this phase.** The goal is to build the UNFIXED package and confirm the vulnerability exists before applying any fix.

### 3.1 Build the unfixed package in mock

Build an SRPM from the current (unfixed) state and do a full mock build:

```bash
centpkg --name=$PACKAGE --namespace=rpms --release=$BRANCH srpm
SRPM_PATH=$(ls -t *.src.rpm | head -1)
mock -r $MOCK_CONFIG --rebuild $SRPM_PATH
```

This pre-fix build MUST succeed — it proves the package builds cleanly before your changes. If it fails, investigate and fix the environment before proceeding.

Save the path to the built RPMs:
```bash
PRE_FIX_RPMS=/var/lib/mock/$MOCK_CONFIG/result/
```

### 3.2 Download, analyze, and prepare the reproducer

Download the reproducer and any resources it needs:

```bash
curl -L "$REPRODUCER_URL" -o /tmp/reproducer-$JIRA_ISSUE
```

**Thoroughly analyze the reproducer before running it:**

1. Read the entire reproducer file to understand what it does, what language/format it is, and how it demonstrates the vulnerability.
2. Identify ALL dependencies the reproducer needs — libraries, headers, tools, compilers, test data files, sample inputs.
3. If the reproducer references external files (test inputs, crafted data, sample images, certificates, etc.), download them. Check if the URLs are in the reproducer itself, in the JIRA issue, or in the upstream bug report. If a test input is embedded (e.g., hex-encoded or base64), extract it.
4. If the reproducer needs to be compiled, identify the correct compiler flags and link libraries by examining the upstream build system or package headers.
5. Determine what "vulnerable" behavior looks like (crash, segfault, assertion failure, wrong output, hang, memory leak) and what "fixed" behavior looks like (clean exit, correct output, no crash).

### 3.3 Run the reproducer against the unfixed package

Install the pre-fix RPMs into the mock chroot and run the reproducer:

```bash
mock -r $MOCK_CONFIG --install /var/lib/mock/$MOCK_CONFIG/result/*.rpm
```

Copy the reproducer (and any required test data files) into the chroot:
```bash
mock -r $MOCK_CONFIG --copyin /tmp/reproducer-$JIRA_ISSUE /tmp/reproducer
# Copy any additional test data files as needed
```

Install any additional dependencies the reproducer needs (compilers, -devel packages, tools):
```bash
mock -r $MOCK_CONFIG --install <dependencies>
```

If the reproducer needs compilation, compile it inside the chroot:
```bash
mock -r $MOCK_CONFIG --shell "cd /tmp && <compile command>"
```

Run the reproducer:
```bash
mock -r $MOCK_CONFIG --shell "cd /tmp && <run command>"
```

**Verify the result matches expected vulnerable behavior.** Record the exact output, exit code, and behavior. If the reproducer does NOT demonstrate the vulnerability against the unfixed package, investigate:
- Are the dependencies correct?
- Does the reproducer target the right version/API?
- Is the test data valid?

Do not proceed until you can confirm the reproducer correctly demonstrates the vulnerability, or you have documented why it cannot (e.g., the vulnerability requires specific runtime conditions).

Clean up the mock chroot for later reuse:
```bash
mock -r $MOCK_CONFIG --clean
```

---

## Phase 4: Apply Patches

### 4.1 Check for dist-git to dist-git backport

If the patch URL is from a dist-git source (`src.fedoraproject.org`, `gitlab.com/redhat/centos-stream/rpms/`, `gitlab.com/redhat/rhel/rpms/`), check what it modifies:

```bash
grep "^diff --git" $JIRA_ISSUE-0.patch
```

If it **only** modifies the `.spec` file: apply those logical changes directly with the Edit tool, skip to Phase 5, and do NOT add Patch tags.

If the dist-git patch modifies any files beyond the `.spec` (i.e., adds or changes `.patch` files, sources, or other files alongside the spec): always use **Option C: Dist-Git Patch Workflow** below. Never use cherry-pick (Option A) for dist-git patches.

### 4.2 Choose backport approach

#### Option A: Cherry-Pick Workflow (Preferred)

Use when patches are upstream commit or PR/MR URLs (not dist-git patches).

**Step 1 - Extract upstream repo info** from the URL:

| URL Pattern | Repo URL | Ref |
|------------|----------|-----|
| `github.com/OWNER/REPO/commit/HASH` | `https://github.com/OWNER/REPO.git` | commit HASH |
| `github.com/OWNER/REPO/pull/N` | `https://github.com/OWNER/REPO.git` | PR N |
| `gitlab.com/OWNER/REPO/-/commit/HASH` | `https://gitlab.com/OWNER/REPO.git` | commit HASH |
| `gitlab.com/OWNER/REPO/-/merge_requests/N` | `https://gitlab.com/OWNER/REPO.git` | MR N |

Strip `.patch` suffix from URLs before parsing. Fall back to Option B if extraction fails.

**Step 2 - Get package version and existing patches:**

```bash
rpmspec -q --qf "%{VERSION}\n" $PACKAGE.spec 2>/dev/null | head -1
grep "^Patch[0-9]*:" $PACKAGE.spec | awk '{print $2}'
```

**Step 3 - Clone upstream repository:**

```bash
git clone $UPSTREAM_REPO_URL $(pwd)-upstream
```

**Step 4 - Checkout base version:**

```bash
cd $(pwd)-upstream
git tag -l "v$VERSION" "V$VERSION" "$VERSION" "release-$VERSION" "$PACKAGE-$VERSION" "*$VERSION*"
git checkout $MATCHING_TAG
```

Save: `UPSTREAM_BASE=$(git rev-parse HEAD)`

If no tag matches, try `git log --oneline --all | grep -i "$VERSION"`. If still nothing, fall back to Option B.

**Step 5 - Apply existing downstream patches** to recreate the current package state:

```bash
# For each existing patch (in spec file order):
git apply --3way "../$PATCH_FILE"
```

After all patches:
```bash
git add -A && git commit -m "Apply downstream patches"
```

Save: `PATCHED_BASE=$(git rev-parse HEAD)`

If patches fail to apply, fall back to Option B.

**Step 6 - Cherry-pick the fix:**

For PRs/MRs, first get the commit list:
```bash
curl -L "$PR_URL.patch" | grep "^From " | awk '{print $2}'
git fetch origin pull/$PR_NUMBER/head:pr-branch
```

Cherry-pick each commit (oldest first, one at a time):
```bash
git cherry-pick $COMMIT_HASH
```

**When conflicts occur** (normal for backporting):
1. `git status` and `git diff` to understand the conflict
2. Understand what the change does and why it conflicts
3. Discard changes to irrelevant files (NEWS, README, etc.): `git checkout --ours $FILE && git add $FILE`
4. Resolve relevant conflicts by adapting code to the older codebase
5. `git add $FILE` for each resolved file
6. `git cherry-pick --continue`

If a commit depends on missing prerequisites: cherry-pick the prerequisite first, manually add the minimal needed code, or adapt to work without it.

**Step 7 - Generate the final patch:**

```bash
git format-patch $PATCHED_BASE..HEAD --stdout > ../$JIRA_ISSUE.patch
cd ..
```

#### Option B: Git AM Workflow (Fallback)

Use when cherry-pick isn't feasible, e.g.:
- the patch comes from a dist-git source (`src.fedoraproject.org`, `gitlab.com/redhat/centos-stream/rpms/`, `gitlab.com/redhat/rhel/rpms/`) and modifies source patches (not just the spec file)
- can't find upstream repo
- can't match base version

```bash
cd $UNPACKED_SOURCES
git am ../$JIRA_ISSUE-0.patch
```

If conflicts: fix them, `find . -name "*.rej" -delete`, `git add -A`, `git am --continue`.

Regenerate:
```bash
git format-patch -1 --stdout > ../$JIRA_ISSUE-0.patch
cd ..
```

---

## Phase 5: Update Spec File

### 5.1 Add Patch tags

Add new Patch tag(s) after the last existing one, with the upstream URL as a comment:

```spec
# $UPSTREAM_PATCH_URL
PatchNNN:       $JIRA_ISSUE.patch
```

Use the next available patch number (check with `grep "^Patch[0-9]*:" $PACKAGE.spec | tail -1`).

### 5.2 Add patch application in %prep (if needed)

- If `%autosetup`: nothing needed (patches auto-applied)
- If `%setup` with manual `%patchN` lines: add `%patchNNN -p1` after the last one

### 5.3 Add changelog entry

Add a new entry at the top of the `%changelog` section using today's date:

```spec
* <Day-of-week> <Mon> <DD> <YYYY> Claude <claude@anthropic.com> - <Version>-<Release>
- Backport fix for $JIRA_ISSUE
- Resolves: $JIRA_ISSUE
```

Get Version and Release from the spec. Use `date "+%a %b %d %Y"` for today's date.

### 5.4 Verify patches apply

```bash
centpkg --name=$PACKAGE --namespace=rpms --release=$BRANCH prep
```

Must exit 0. Ignore libtoolize warnings. If it fails, fix the patch or spec and retry.

---

## Phase 6: Build Verification

### 6.1 Generate SRPM

```bash
centpkg --name=$PACKAGE --namespace=rpms --release=$BRANCH srpm
```

Save: `$SRPM_PATH` (the `*.src.rpm` file).

### 6.2 Build with mock

```bash
mock -r $MOCK_CONFIG --rebuild $SRPM_PATH
```

If mock **fails**, check the log at `/var/lib/mock/$MOCK_CONFIG/result/build.log`, analyze the error, go back to Phase 4 or 5 to fix, regenerate SRPM, and retry.

The mock build must succeed before proceeding.

---

## Phase 7: Post-Fix CVE Verification (REQUIRED when REPRODUCER_URL is non-empty)

**If Phase 3 was executed, you MUST execute this phase.** Verify the fix resolves the vulnerability.

### 7.1 Install the fixed RPMs and run the reproducer

Use the same mock approach as Phase 3, but with the post-fix RPMs from Phase 6:

```bash
mock -r $MOCK_CONFIG --install /var/lib/mock/$MOCK_CONFIG/result/*.rpm
```

Copy the reproducer and any test data into the chroot, install dependencies, compile if needed, and run — exactly as in Phase 3.

### 7.2 Compare results

- **Pre-fix** (Phase 3 result): vulnerability was confirmed (crash, wrong output, etc.)
- **Post-fix** (this phase): vulnerability must be resolved (no crash, correct output, clean exit, etc.)

If the fix does NOT resolve the vulnerability, go back to Phase 4 to investigate and adjust the backport.

Clean up the mock chroot:
```bash
mock -r $MOCK_CONFIG --clean
```

---

## Phase 8: Commit

Stage and commit on the `$BRANCH-claude-test-$TIMESTAMP` branch:

```bash
git add $PACKAGE.spec
git add $JIRA_ISSUE.patch    # cherry-pick workflow
# or: git add $JIRA_ISSUE-*.patch  # git-am workflow
git commit -m "Backport fix for $JIRA_ISSUE

Upstream patches:
  - $PATCH_URL

Resolves: $JIRA_ISSUE"
```

---

## Phase 9: Cleanup

Remove all temporary files and directories created during the backport process.

### 9.1 Remove upstream clone

```bash
rm -rf $(pwd)-upstream
```

### 9.2 Remove unpacked sources

Remove the directory created by `centpkg prep` (e.g., `$PACKAGE-$VERSION/`):
```bash
rm -rf $UNPACKED_SOURCES
```

### 9.3 Remove downloaded source tarballs

Remove tarballs downloaded by `centpkg sources`:
```bash
# Remove any tarballs/archives that were downloaded (e.g., *.tar.gz, *.tar.xz, *.tar.bz2)
rm -f *.tar.gz *.tar.xz *.tar.bz2 *.tgz
```

### 9.4 Remove SRPMs and temporary patches

```bash
rm -f *.src.rpm
rm -f $JIRA_ISSUE-*.patch   # Remove downloaded raw patches (the adapted patch is committed)
```

### 9.5 Remove reproducer files

```bash
rm -f /tmp/reproducer-$JIRA_ISSUE*
```

### 9.6 Clean mock chroot

```bash
mock -r $MOCK_CONFIG --clean
```

---

## Output

Output a summary when complete:

```
## Backport Result

- **JIRA Issue**: $JIRA_ISSUE
- **Package**: $PACKAGE
- **Branch**: $BRANCH (working branch: $BRANCH-claude-test-$TIMESTAMP)
- **Workflow**: cherry-pick / git-am / spec-only
- **Patch Files**: list of created patches
- **SRPM**: $SRPM_PATH
- **Mock Build**: passed / failed
- **Status**: Success / Failed
```

If CVE verification was performed:
```
## CVE Verification

- **Reproducer**: $REPRODUCER_URL
- **Pre-fix**: (describe: crash, wrong output, etc.)
- **Post-fix**: (describe: no crash, correct output, etc.)
- **Verdict**: Fix verified / Fix NOT verified
```

If something failed, explain what went wrong and suggest next steps.
