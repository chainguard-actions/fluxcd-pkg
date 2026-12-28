<!-- markdownlint-disable -->

# Hardening Report: fluxcd--pkg--actions--helm/version/v0.21.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--pkg--actions--helm/version/v0.21.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are placed directly in the run: script. Line 17: `VERSION=${{ inputs.version }}`. The input is pasted into the script without quotes, so a value such as `1.0; malicious-cmd` runs as a shell command. Line 19: `curl -fsSL -H "Authorization: token ${{github.token}}" ...` also places an expression straight into the script. Fix: pass both values through env: (for example INPUT_VERSION and GITHUB_TOKEN) and reference them double-quoted. Rule (b): line 25 `if [[ ! $VERSION = v* ]]` expands the input-derived VERSION without quotes. Use `"$VERSION"` on the left side and keep the v* pattern unquoted.

Locations:

- `action.yml:17`
- `action.yml:19`
- `action.yml:25`

### github-env-injection (severity: high)

`echo "$HELM_TOOL_DIR" >> "$GITHUB_PATH"` writes a value built from the untrusted inputs.version (through VERSION) and from RUNNER_TOOL_CACHE. Newlines are not stripped with `printf '%s' ... | tr -d '\n\r'` first, so a version containing newlines could add arbitrary PATH entries.

Locations:

- `action.yml:60`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Download the binary to the runner's cache dir"; move to env: map

Locations:

- `action.yml:17`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

All three findings are fixed in hardened/action/action.yml. I haven't run the action to test it.

- **script-injection and static-inline-injection:** `inputs.version` and `github.token` were written straight into the script. They now come in through the step's `env:` block as `INPUT_VERSION` and `GITHUB_TOKEN`, and the script reads them double-quoted (`VERSION="$INPUT_VERSION"`). The version check now quotes the variable as `[[ ! "$VERSION" = v* ]]`, with the `v*` pattern left unquoted.
- **github-env-injection:** the Helm tool directory has newline and carriage-return characters stripped (`printf '%s' ... | tr -d '\n\r'`) before it is written to `$GITHUB_PATH`.

No other behaviour changed.

