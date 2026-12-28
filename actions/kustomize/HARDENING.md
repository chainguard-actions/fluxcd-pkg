<!-- markdownlint-disable -->

# Hardening Report: fluxcd--pkg--actions--kustomize/version/v0.21.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--pkg--actions--kustomize/version/v0.21.0** was hardened automatically. 3 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are placed straight into the run: script of the 'Download the binary' step. Line 18: `VERSION=${{ inputs.version }}`. Line 20: `curl -fsSL -H "Authorization: token ${{github.token}}" ...`. The template is filled in before bash parses the script, so a crafted version input (for example `1; malicious-cmd`) runs as shell code. Fix: pass inputs.version and github.token through env: variables (such as INPUT_VERSION and GITHUB_TOKEN) and reference them double-quoted ("$INPUT_VERSION").

Locations:

- `action.yml:18`
- `action.yml:20`

### github-env-injection (severity: high)

Line 82, `echo "$KUSTOMIZE_TOOL_DIR" >> "$GITHUB_PATH"`, writes KUSTOMIZE_TOOL_DIR to $GITHUB_PATH without stripping newlines. That value is built from VERSION (taken from inputs.version, or from an API response) and the inherited RUNNER_TOOL_CACHE. If VERSION contains a newline, extra PATH entries get injected. Fix: run `printf '%s' "$KUSTOMIZE_TOOL_DIR" | tr -d '\n\r'` right before the write.

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Download the binary to the runner's cache dir"; move to env: map

Locations:

- `action.yml:18`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection

**Notes:**

I edited action.yml so that inputs.version and github.token now reach the 'Download the binary' step through its env: block (INPUT_VERSION and GITHUB_TOKEN). The script reads them as quoted variables, so a crafted version input can't run as shell code. Before KUSTOMIZE_TOOL_DIR is written to $GITHUB_PATH, newlines and carriage returns are now stripped from it with tr -d '\n\r'. Nothing else in the step changed. I haven't run the action or a new analysis pass to confirm the findings clear.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In action.yml, I changed `if [[ ! $VERSION = v* ]]` to `if [[ "$VERSION" != v* ]]`. The variable is now quoted and the v* pattern on the right stays unquoted, so it still works as a pattern and the logic is the same. I also quoted `$KUSTOMIZE_EXEC_FILE` in the tar command. That variable is a fixed value set by the script, not workflow input, so this was only for consistency. Nothing was run or tested.

