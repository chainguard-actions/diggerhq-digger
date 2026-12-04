<!-- markdownlint-disable -->

# Hardening Report: diggerhq--digger/sandbox-sidecar/v0.1.0.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **diggerhq--digger/sandbox-sidecar/v0.1.0.7** was hardened automatically. 22 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): expressions are placed straight into run: scripts in action.yml. Each step below needs its own fix: move the expression into an env: variable and expand it double-quoted in the script. Affected steps: (1) step 'digger run' at line 279: `run: echo digger run ${{ inputs.id }}`. (2) 'Validate Input Configuration for Google' at line 308: `if [[ -z ${{ toJSON(inputs.google-auth-credentials) }} && -z "${{ inputs.google-workload-identity-provider }}" ]]`, plus inputs.google-service-account. (3) 'retrieve cache dir' at line 380: `CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}`. (4) 'restore-s3-cache' at line 400: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, plus the REGION and PREFIX inputs and `${{ github.action_path }}`. (5) 'Setup Checkov' at line 500: `pip3 install -U checkov==${{ inputs.checkov-version }}`. (6) 'Copy Digger CLI go.sum for cache key' at lines 521/523: `if [[ "${{ inputs.local-dev-mode }}" == "true" ]]` and `elif [[ ${{ inputs.ee }} == "true" ]]`. (7) 'build and run digger' at line 584: `if [[ ${{ inputs.ee }} == "true" ]]` and `if [[ ${{ inputs.fips }} == "true" ]]`. (8) 'download, install, and run digger' at lines 642/644: `echo "Runner OS: ${{ runner.os }}, Arch: ${{ runner.arch }}..."`, `if [[ ${{ inputs.ee }} == "true" ]]` and `${{ inputs.fips }}`. (9) 'run digger in local dev mode' at line 731: `RAW="${{ inputs.local-dev-cli-path }}"`. The value is checked later in the script, but by then template substitution has already run. (10) 'save-s3-cache' at line 762: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, plus REGION, PREFIX and github.action_path.

Locations:

- `action.yml:279`
- `action.yml:308`
- `action.yml:380`
- `action.yml:400`
- `action.yml:500`
- `action.yml:521`
- `action.yml:584`
- `action.yml:642`
- `action.yml:731`
- `action.yml:762`

### github-env-injection (severity: high)

Step 'retrieve cache dir' sets CACHE_DIR from inputs.terraform-cache-dir and writes it to $GITHUB_ENV unsanitized: `echo "TF_PLUGIN_CACHE_DIR=$CACHE_DIR" >> $GITHUB_ENV`, and the same for TG_PROVIDER_CACHE_DIR and TERRAGRUNT_PROVIDER_CACHE_DIR. The value is not passed through `printf '%s' ... | tr -d '\n\r'` first, so a newline in the input can inject extra environment variables.

Locations:

- `action.yml:383`

### github-env-injection (severity: high)

Step 'Setup tfenv' builds TFENV_DIR from the inherited process env var HOME (`TFENV_DIR="${HOME:-/opt}/.tfenv"`). It writes `echo "$TFENV_DIR/bin" >> "$GITHUB_PATH"` with no `printf '%s' ... | tr -d '\n\r'` step. This is case (e): a composite action forwarding an env var that the calling workflow can set.

Locations:

- `action.yml:434`

### github-env-injection (severity: high)

Step 'Setup Terragrunt' builds BIN_DIR from the inherited process env var RUNNER_TEMP (`BIN_DIR="$RUNNER_TEMP/terragrunt-bin"`). It writes `echo "$BIN_DIR" >> "$GITHUB_PATH"` with no `printf '%s' ... | tr -d '\n\r'` step. This is case (e): a composite action forwarding an env var that the calling workflow can set.

Locations:

- `action.yml:475`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.id }}" appears directly in run: block of step "digger run ${{github.event.inputs.id}}"; move to env: map

Locations:

- `action.yml:280`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-workload-identity-provider }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:308`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-workload-identity-provider }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:310`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-service-account }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:310`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:400`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-region }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:401`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket-prefix }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:402`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.checkov-version }}" appears directly in run: block of step "Setup Checkov"; move to env: map

Locations:

- `action.yml:500`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-mode }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:521`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:523`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:584`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:589`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:644`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:645`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-cli-path }}" appears directly in run: block of step "run digger in local dev mode"; move to env: map

Locations:

- `action.yml:731`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:762`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-region }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:763`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket-prefix }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:764`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

In action.yml, I moved every ${{ }} expression out of run: scripts and into each step's env: block. The scripts now read them as double-quoted shell variables. The steps changed are: digger run (INPUT_ID), Google validation (GOOGLE_AUTH_CREDENTIALS, GOOGLE_WIF_PROVIDER, GOOGLE_SERVICE_ACCOUNT), retrieve cache dir (INPUT_CACHE_DIR), restore-s3-cache and save-s3-cache (the three S3 inputs; github.action_path is now $GITHUB_ACTION_PATH), Setup Checkov (CHECKOV_VERSION), the go.sum copy (LOCAL_DEV_MODE, INPUT_EE), build/download digger (INPUT_EE, INPUT_FIPS; runner.os/arch are now $RUNNER_OS/$RUNNER_ARCH) and local dev mode (INPUT_LOCAL_DEV_CLI_PATH). I removed newlines from CACHE_DIR with printf | tr -d '\n\r' before it is written to GITHUB_ENV, and did the same for the TFENV_DIR/bin and BIN_DIR values written to GITHUB_PATH. Nothing was run or tested; I only re-searched action.yml to confirm no ${{ }} expression is left inside a run: block. I left alone the github.action_ref expressions that set DIGGER_VERSION and ACTION_REF in env:. They are not inside run: scripts, and action.yml never mentions its own repository, so they are swapped for upstream_ref after hardening.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In action.yml, the 'run digger in local dev mode' step ran the resolved binary path as a bare $BIN. It now runs as "$BIN", so the path can't be split on whitespace or expanded as a glob. Nothing else in the step changed. The step takes no arguments, so it behaves the same for any normal path. Not tested by running the workflow.

