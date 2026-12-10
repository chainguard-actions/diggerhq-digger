<!-- markdownlint-disable -->

# Hardening Report: diggerhq--digger/v0.6.156

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **diggerhq--digger/v0.6.156** was hardened automatically. 33 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Step 'digger run' (rule a): the run line interpolates an input directly: `run: echo digger run ${{ inputs.id }}`.

Locations:

- `action.yml:283`

### script-injection (severity: high)

Step 'Validate Input Configuration for Google' (rule a): inputs are interpolated directly into the shell, unquoted in one case: `if [[ -z ${{ toJSON(inputs.google-auth-credentials) }} && -z "${{ inputs.google-workload-identity-provider }}" ]]` and `elif [[ ! -z "${{ inputs.google-workload-identity-provider }}" && -z "${{ inputs.google-service-account }}" ]]`.

Locations:

- `action.yml:312`
- `action.yml:314`

### script-injection (severity: high)

Step 'retrieve cache dir' (rule a): `CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}` puts inputs.terraform-cache-dir straight into the script with no quotes.

Locations:

- `action.yml:384`

### script-injection (severity: high)

Step 'restore-s3-cache' (rule a): `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-download.bash"` all put expressions directly into the script.

Locations:

- `action.yml:404`

### script-injection (severity: high)

Step 'Setup Checkov' (rule a): `pip3 install -U checkov==${{ inputs.checkov-version }}` puts the input into the shell without quotes.

Locations:

- `action.yml:584`

### script-injection (severity: high)

Step 'Copy Digger CLI go.sum for cache key' (rule a): `if [[ "${{ inputs.local-dev-mode }}" == "true" ]]` and `elif [[ ${{ inputs.ee }} == "true" ]]` put inputs directly into the script.

Locations:

- `action.yml:605`
- `action.yml:607`

### script-injection (severity: high)

Step 'create cache dir' (rule b): `mkdir -p $GITHUB_WORKSPACE/cache` expands an inherited environment variable without quotes.

Locations:

- `action.yml:627`

### script-injection (severity: high)

Step 'build and run digger' (rule a): `if [[ ${{ inputs.ee }} == "true" ]]` and `if [[ ${{ inputs.fips }} == "true" ]]` put inputs directly into the script without quotes. Rule (b) also applies: `cd $GITHUB_ACTION_PATH/ee/cli`, `cd $GITHUB_ACTION_PATH/cli` and `cd $GITHUB_WORKSPACE` are unquoted.

Locations:

- `action.yml:668`
- `action.yml:673`

### script-injection (severity: high)

Step 'download, install, and run digger' (rule a): `echo "Runner OS: ${{ runner.os }}, Arch: ${{ runner.arch }}, ..."`, `if [[ ${{ inputs.ee }} == "true" ]]`, `if [[ ${{ inputs.fips }} == "true" ]]` and `echo "2. Binary for ${{ runner.os }}-${{ runner.arch }} ..."` all put expressions directly into the script. Rule (b) also applies: `cd $GITHUB_WORKSPACE` is unquoted.

Locations:

- `action.yml:726`
- `action.yml:728`
- `action.yml:729`
- `action.yml:745`

### script-injection (severity: high)

Step 'run digger in local dev mode' (rule a): `RAW="${{ inputs.local-dev-cli-path }}"` puts the input into the script before the validation check runs, so the check does not protect it. Rule (b) also applies: `cd $GITHUB_WORKSPACE` and `$BIN` are unquoted.

Locations:

- `action.yml:815`

### script-injection (severity: high)

Step 'save-s3-cache' (rule a): `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-upload.bash"` all put expressions directly into the script.

Locations:

- `action.yml:846`

### github-env-injection (severity: high)

Step 'retrieve cache dir': CACHE_DIR comes from inputs.terraform-cache-dir and is written to $GITHUB_ENV with no `printf '%s' | tr -d '\n\r'` sanitization: `echo "TF_PLUGIN_CACHE_DIR=$CACHE_DIR" >> $GITHUB_ENV`. The same applies to TG_PROVIDER_CACHE_DIR and TERRAGRUNT_PROVIDER_CACHE_DIR. A newline in the input could inject arbitrary environment variables.

Locations:

- `action.yml:387`
- `action.yml:388`
- `action.yml:389`

### github-env-injection (severity: high)

Step 'Setup Terraform': BIN_DIR is built from TOOL_CACHE_DIR (inputs.tool-cache-dir) and TF_VERSION (inputs.terraform-version). The glob check `[0-9]*.[0-9]*.[0-9]*` does not reject newlines. BIN_DIR is written with `echo "$BIN_DIR" >> "$GITHUB_PATH"` and no tr -d '\n\r' sanitization.

Locations:

- `action.yml:481`

### github-env-injection (severity: high)

Step 'Setup tfenv': `echo "$TFENV_DIR/bin" >> "$GITHUB_PATH"` writes a path built from the inherited $HOME variable without sanitizing it.

Locations:

- `action.yml:505`

### github-env-injection (severity: high)

Step 'Setup Terragrunt': BIN_DIR is built from TOOL_CACHE_DIR (inputs.tool-cache-dir) and TG_VERSION (inputs.terragrunt-version, never validated). It is written with `echo "$BIN_DIR" >> "$GITHUB_PATH"` and no tr -d '\n\r' sanitization.

Locations:

- `action.yml:559`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.id }}" appears directly in run: block of step "digger run ${{github.event.inputs.id}}"; move to env: map

Locations:

- `action.yml:284`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-workload-identity-provider }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:312`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-workload-identity-provider }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:314`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-service-account }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:314`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:404`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-region }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:405`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket-prefix }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:406`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.checkov-version }}" appears directly in run: block of step "Setup Checkov"; move to env: map

Locations:

- `action.yml:584`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-mode }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:605`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:607`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:668`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:673`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:728`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:729`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-cli-path }}" appears directly in run: block of step "run digger in local dev mode"; move to env: map

Locations:

- `action.yml:815`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:846`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-region }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:847`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket-prefix }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:848`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

action.yml: every ${{ }} expression that sat inside a run: block is now in the step's env: block and referenced as a double-quoted bash variable. Steps changed: digger run, Validate Google config, retrieve cache dir, restore/save s3 cache (action_path is now $GITHUB_ACTION_PATH), Setup Checkov, the go.sum copy step, build and run digger, download/install/run digger (runner.os/arch are now $RUNNER_OS/$RUNNER_ARCH), and local dev mode. In 'retrieve cache dir' the default ($GITHUB_WORKSPACE/cache) is now worked out in bash. Newlines are stripped from the cache dir before it goes to GITHUB_ENV, and from the terraform, tfenv and terragrunt directories before they go to GITHUB_PATH. Unquoted $GITHUB_WORKSPACE, $GITHUB_ACTION_PATH, $BIN and the PATH assignments are now quoted. The github.action_ref uses were left alone: they only pick the upstream diggerhq release, and they get replaced with upstream_ref after this step. Checking was limited to a regex search that found no ${{ }} left in a run: line. Nothing was run, so these changes are untested.

