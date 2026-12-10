<!-- markdownlint-disable -->

# Hardening Report: diggerhq--digger/v0.6.157

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **diggerhq--digger/v0.6.157** was hardened automatically. 33 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'digger run' step puts an input expression straight into the run script: `run: echo digger run ${{ inputs.id }}`.

Locations:

- `action.yml:283`

### script-injection (severity: high)

Rule (a): the 'Validate Input Configuration for Google' step expands inputs inside the shell script: `if [[ -z ${{ toJSON(inputs.google-auth-credentials) }} && -z "${{ inputs.google-workload-identity-provider }}" ]]` and `elif [[ ! -z "${{ inputs.google-workload-identity-provider }}" && -z "${{ inputs.google-service-account }}" ]]`.

Locations:

- `action.yml:312`
- `action.yml:314`

### script-injection (severity: high)

Rule (a): the 'retrieve cache dir' step expands `CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}` directly into the script, without quotes.

Locations:

- `action.yml:384`

### script-injection (severity: high)

Rule (a): the 'restore-s3-cache' step puts expressions in the script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-download.bash"`.

Locations:

- `action.yml:404`

### script-injection (severity: high)

Rule (a): the 'Setup Checkov' step expands an input without quotes: `pip3 install -U checkov==${{ inputs.checkov-version }}`.

Locations:

- `action.yml:584`

### script-injection (severity: high)

Rule (a): the 'Copy Digger CLI go.sum for cache key' step puts inputs in the script: `if [[ "${{ inputs.local-dev-mode }}" == "true" ]]` and `elif [[ ${{ inputs.ee }} == "true" ]]`.

Locations:

- `action.yml:605`
- `action.yml:607`

### script-injection (severity: high)

Rule (a): the 'build and run digger' step expands inputs without quotes: `if [[ ${{ inputs.ee }} == "true" ]]` and `if [[ ${{ inputs.fips }} == "true" ]]`. Rule (b): it also uses env vars without quotes in `cd $GITHUB_ACTION_PATH/ee/cli`, `cd $GITHUB_ACTION_PATH/cli` and `cd $GITHUB_WORKSPACE`.

Locations:

- `action.yml:668`
- `action.yml:673`

### script-injection (severity: high)

Rule (a): the 'download, install, and run digger' step puts expressions in the script: `echo "Runner OS: ${{ runner.os }}, Arch: ${{ runner.arch }}, ..."`, `if [[ ${{ inputs.ee }} == "true" ]]`, `if [[ ${{ inputs.fips }} == "true" ]]` and `echo "2. Binary for ${{ runner.os }}-${{ runner.arch }} might not be available"`. Rule (b): it also runs `cd $GITHUB_WORKSPACE` without quotes.

Locations:

- `action.yml:726`
- `action.yml:728`
- `action.yml:729`
- `action.yml:745`

### script-injection (severity: high)

Rule (a): the 'run digger in local dev mode' step expands an input before validating it: `RAW="${{ inputs.local-dev-cli-path }}"`. The expression is substituted before the shell runs, so the regex check that follows cannot stop injection.

Locations:

- `action.yml:815`

### script-injection (severity: high)

Rule (a): the 'save-s3-cache' step puts expressions in the script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-upload.bash"`.

Locations:

- `action.yml:846`

### script-injection (severity: high)

Rule (b): the 'create cache dir' step uses an inherited env var without quotes: `mkdir -p $GITHUB_WORKSPACE/cache`.

Locations:

- `action.yml:628`

### github-env-injection (severity: high)

The 'retrieve cache dir' step writes CACHE_DIR to $GITHUB_ENV (`echo "TF_PLUGIN_CACHE_DIR=$CACHE_DIR" >> $GITHUB_ENV`, plus the TG_PROVIDER_CACHE_DIR and TERRAGRUNT_PROVIDER_CACHE_DIR lines). CACHE_DIR comes from inputs.terraform-cache-dir, and there is no `printf '%s' ... | tr -d '\n\r'` step before the writes. A newline in the input could inject arbitrary environment variables.

Locations:

- `action.yml:387`
- `action.yml:388`
- `action.yml:389`

### github-env-injection (severity: high)

The 'Setup Terraform' step runs `echo "$BIN_DIR" >> "$GITHUB_PATH"`. BIN_DIR is built from inputs.tool-cache-dir (TOOL_CACHE_DIR) and inputs.terraform-version (TF_VERSION). The case check `[0-9]*.[0-9]*.[0-9]*` uses glob `*`, which matches newlines. Neither value is passed through `tr -d '\n\r'`.

Locations:

- `action.yml:481`

### github-env-injection (severity: high)

The 'Setup tfenv' step runs `echo "$TFENV_DIR/bin" >> "$GITHUB_PATH"`. TFENV_DIR comes from the inherited process env var HOME (`TFENV_DIR="${HOME:-/opt}/.tfenv"`), which the calling workflow controls. It is not sanitized.

Locations:

- `action.yml:505`

### github-env-injection (severity: high)

The 'Setup Terragrunt' step runs `echo "$BIN_DIR" >> "$GITHUB_PATH"`. BIN_DIR is built from inputs.tool-cache-dir (TOOL_CACHE_DIR) and inputs.terragrunt-version (TG_VERSION). Neither is validated or passed through `tr -d '\n\r'`.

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

I fixed every reported injection finding in action.yml. Nothing was run or tested after the edits.

- **Expressions moved to env:** Every `${{ }}` expression in a `run:` script now goes through the step's `env:` block. This covers `inputs.id`, the Google auth inputs, terraform-cache-dir, the S3 bucket, region and prefix, `github.action_path` (now the runner's own `$GITHUB_ACTION_PATH`), checkov-version, local-dev-mode, ee, fips and local-dev-cli-path. `runner.os` and `runner.arch` are replaced by the runner's own `$RUNNER_OS` and `$RUNNER_ARCH`. Every place these values are used is double-quoted.
- **Google check:** this step used to test `toJSON(...)` of the credentials. It now tests the credentials input directly with `-z`, which gives the same result: the check passes only when the input is empty.
- **Unquoted variables:** `$GITHUB_WORKSPACE`, `$GITHUB_ACTION_PATH` and `$BIN` are now quoted.
- **Newline stripping:** before anything is written to `$GITHUB_ENV` or `$GITHUB_PATH`, newlines are removed with `printf '%s' ... | tr -d '\n\r'`. This applies to the cache directory value in the 'retrieve cache dir' step and the bin directories added to `PATH` in Setup Terraform, Setup tfenv and Setup Terragrunt.

I left the two `github.action_ref` uses inside `${{ }}` expressions alone: the version check and the `DIGGER_VERSION` used to download releases from diggerhq/digger. The action.yml never refers to its own repository, so the pipeline should automatically replace those with upstream_ref (v0.6.157). It's worth checking that this happened, because if it didn't, the prebuilt download will look for a release that doesn't exist.

