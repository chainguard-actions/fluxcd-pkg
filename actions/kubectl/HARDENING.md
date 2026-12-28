<!-- markdownlint-disable -->

# Hardening Report: fluxcd--pkg--actions--kubectl/version/v0.21.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--pkg--actions--kubectl/version/v0.21.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are placed directly inside the run: script. Line 17: `VERSION=${{ inputs.version }}`, where the input is unquoted, so it is shell-parsed and can run commands. Line 19: `curl -fsSL -H "Authorization: token ${{github.token}}" ...`. Fix: pass inputs.version and github.token through env: variables (e.g. INPUT_VERSION, GH_TOKEN) and use them in double quotes. Rule (b): values derived from the input are expanded without quotes. Line 25: `[[ ! $VERSION = v* ]]`. Line 60: `openssl sha1 -sha256 ${KUBECTL_TARGET_FILE}`. Line 61: `cat ${KUBECTL_SHA256_FILE}`. Both file paths are built from VERSION.

Locations:

- `action.yml:17`
- `action.yml:19`
- `action.yml:25`
- `action.yml:60`
- `action.yml:61`

### github-env-injection (severity: high)

Line 74: `echo "$KUBECTL_TOOL_DIR" >> "$GITHUB_PATH"` writes a value built from inputs.version (VERSION) and the inherited RUNNER_TOOL_CACHE without first running printf '%s' ... | tr -d '\n\r'. A newline in the value would add extra PATH entries.

Locations:

- `action.yml:74`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Download the binary to the runner's cache dir"; move to env: map

Locations:

- `action.yml:17`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

All three findings are fixed in action.yml. I haven't run the action after the changes.

- **script-injection and static-inline-injection:** `inputs.version` and `github.token` now come in through the step's `env:` block as INPUT_VERSION and GH_TOKEN. The script reads them as "$INPUT_VERSION" and ${GH_TOKEN}, both in double quotes, so neither value is pasted into the script as text any more.
- **Unquoted values from VERSION:** "$VERSION" in the `v*` check and the two file paths given to `openssl` and `cat` are now quoted. I also quoted $DL_DIR in the cleanup `trap` line, which wasn't in the findings.
- **github-env-injection:** KUBECTL_TOOL_DIR is passed through `printf '%s' ... | tr -d '\n\r'` before it is written to $GITHUB_PATH, so a newline in the value can't add extra PATH entries.

One behaviour change: upstream's unquoted `VERSION=${{ inputs.version }}` would break on a version containing a space, but the value is now taken as-is. A normal version string works exactly as before.

