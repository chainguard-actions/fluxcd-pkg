<!-- markdownlint-disable -->

# Hardening Report: fluxcd--pkg--actions--sops/version/v0.21.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--pkg--actions--sops/version/v0.21.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) is violated: the step 'Download the binary to the runner's cache dir' puts expressions directly into the run: script. Line 17: `VERSION=${{ inputs.version }}`. This is an unquoted input that gets substituted into the script before bash runs it, so a version value like `1; malicious_cmd` runs as a shell command. Line 19: `curl -fsSL -H "Authorization: token ${{github.token}}" ...`. Fix: pass both values through env: (e.g. INPUT_VERSION: ${{ inputs.version }}, GITHUB_TOKEN: ${{ github.token }}) and quote every expansion, e.g. `VERSION="$INPUT_VERSION"` and `[[ ! "$VERSION" = v* ]]`.

Locations:

- `action.yaml:17`
- `action.yaml:19`

### github-env-injection (severity: high)

The line `echo "$SOPS_TOOL_DIR" >> "$GITHUB_PATH"` writes SOPS_TOOL_DIR to $GITHUB_PATH without first removing newlines. SOPS_TOOL_DIR is built as "${RUNNER_TOOL_CACHE}/sops/${VERSION}/${OS}/${ARCH}", and VERSION comes from inputs.version (or from an API response). RUNNER_TOOL_CACHE and the other values are inherited process env. A newline in the value would add extra attacker-chosen PATH entries. Fix: strip newlines right before the write: `safe=$(printf '%s' "$SOPS_TOOL_DIR" | tr -d '\n\r'); echo "$safe" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:78`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Download the binary to the runner's cache dir"; move to env: map

Locations:

- `action.yml:17`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection

**Notes:**

I fixed all three findings in hardened/action/action.yaml. Nothing was run to test it.

- **script-injection and static-inline-injection:** `inputs.version` and `github.token` no longer appear inside the script. They are passed in through the step's `env:` block as `INPUT_VERSION` and `GITHUB_TOKEN`, and the script uses them quoted: `VERSION="$INPUT_VERSION"` and `Authorization: token $GITHUB_TOKEN`. I also added quotes to the `v*` prefix check (`[[ ! "$VERSION" = v* ]]`).
- **github-env-injection:** newlines are now removed from `SOPS_TOOL_DIR` with `tr -d '\n\r'` before it is written to `$GITHUB_PATH`.

One small behaviour change: upstream's unquoted `VERSION=${{ inputs.version }}` would make the step fail if the version value contained spaces. With the quoted form, that value is kept whole as one string instead.

