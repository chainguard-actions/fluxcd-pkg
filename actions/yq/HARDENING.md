<!-- markdownlint-disable -->

# Hardening Report: fluxcd--pkg--actions--yq/version/v0.21.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--pkg--actions--yq/version/v0.21.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are put straight into the run: script of the 'Download the binary' step: `VERSION=${{ inputs.version }}` (line 17) and `curl -fsSL -H "Authorization: token ${{github.token}}" ...` (line 19). Because inputs.version is template-substituted before the shell runs, a caller-supplied value can inject arbitrary shell commands. Fix: pass inputs.version and github.token through env: variables (e.g. INPUT_VERSION, GH_TOKEN) and reference them double-quoted. Rule (b) also applies: line 25 `[[ ! $VERSION = v* ]]` expands the input-derived variable unquoted. It should be quoted as "$VERSION".

Locations:

- `action.yml:17`
- `action.yml:19`
- `action.yml:25`

### github-env-injection (severity: high)

`echo "$YQ_TOOL_DIR" >> "$GITHUB_PATH"` writes a value built from the untrusted inputs.version (YQ_TOOL_DIR="${RUNNER_TOOL_CACHE}/yq/${VERSION}/...") to GITHUB_PATH. It is not sanitized first with `printf '%s' ... | tr -d '\n\r'`, so a version containing newlines would add arbitrary PATH entries.

Locations:

- `action.yml:79`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Download the binary to the runner's cache dir"; move to env: map

Locations:

- `action.yml:17`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

Moved inputs.version and github.token into the step's env: block as INPUT_VERSION and GH_TOKEN, and replaced the inline expressions with quoted variable references. Quoted $VERSION in the [[ ]] test; the v* pattern stays unquoted so it still matches as a pattern. The YQ_TOOL_DIR value now has newlines and carriage returns stripped before it is written to $GITHUB_PATH. Nothing was run to test these changes.

