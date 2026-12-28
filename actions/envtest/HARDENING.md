<!-- markdownlint-disable -->

# Hardening Report: fluxcd--pkg--actions--envtest/version/v0.21.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--pkg--actions--envtest/version/v0.21.0** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): inputs.envtest_version is placed straight into the run script with an expression: `echo "VERSION=${{ inputs.envtest_version }}" >> "$GITHUB_ENV"`. A crafted input can inject shell commands. Fix: pass the input through an env: variable and expand it as "$ENVTEST_VERSION".

Locations:

- `action.yml:28`

### script-injection (severity: high)

Rule (a): github.token is placed straight into the run script with an expression: `curl -fsSL -H "Authorization: token ${{github.token}}" ...`. Fix: pass it through an env: variable, e.g. GH_TOKEN, and reference "$GH_TOKEN".

Locations:

- `action.yml:33`

### script-injection (severity: high)

Rule (a): inputs.k8s_version is placed straight into the run script, and the value is not quoted: `K8S_VERSION=${{ inputs.k8s_version }}`. A crafted input can inject shell commands. Fix: pass it through an env: variable and use it as "$INPUT_K8S_VERSION".

Locations:

- `action.yml:69`

### github-env-injection (severity: high)

inputs.envtest_version is written straight to $GITHUB_ENV with no newline stripping: `echo "VERSION=${{ inputs.envtest_version }}" >> "$GITHUB_ENV"`. A newline in the input can set any environment variable, such as LD_PRELOAD or NODE_OPTIONS. Fix: strip newlines with printf '%s' "$VAL" | tr -d '\n\r' before writing.

Locations:

- `action.yml:28`

### github-env-injection (severity: high)

SETUPENVTEST_TOOL_DIR is built from inherited env vars, VERSION (set from the envtest_version input in an earlier step) and RUNNER_TOOL_CACHE. It is written to $GITHUB_PATH with no newline stripping: `echo "$SETUPENVTEST_TOOL_DIR" >> "$GITHUB_PATH"`. A newline in the value would add extra entries to PATH.

Locations:

- `action.yml:64`

### github-env-injection (severity: high)

ENVTEST_ASSETS_PATH is the output of a command run with K8S_VERSION, which comes from inputs.k8s_version. It is written to $GITHUB_ENV with no newline stripping: `echo "KUBEBUILDER_ASSETS='$ENVTEST_ASSETS_PATH'" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:81`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.envtest_version }}" appears directly in run: block of step "Use specified version to install"; move to env: map

Locations:

- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.k8s_version }}" appears directly in run: block of step "Install the specified version of envtest"; move to env: map

Locations:

- `action.yml:69`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

All findings were in action.yml.
- The envtest_version input, github.token and the k8s_version input no longer appear as ${{ }} expressions in run: scripts. Each is now passed in through the step's env: block (ENVTEST_VERSION, GH_TOKEN, INPUT_K8S_VERSION) and used as a double-quoted shell variable.
- Newlines and carriage returns are now stripped with tr before anything is written to the job's environment: VERSION and KUBEBUILDER_ASSETS before they go into $GITHUB_ENV, and the setup-envtest tool directory before it goes into $GITHUB_PATH.
- Behaviour should otherwise match upstream. One small change: K8S_VERSION is now a quoted assignment where upstream left it unquoted, which makes no difference for a single version value.
- No tests were run.

