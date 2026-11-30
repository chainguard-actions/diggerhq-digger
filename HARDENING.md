<!-- markdownlint-disable -->

# Hardening Report: diggerhq--digger/v0.6.148

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **diggerhq--digger/v0.6.148** was hardened automatically. 29 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'digger run' interpolates an expression straight into run: `run: echo digger run ${{ inputs.id }}`.

Locations:

- `action.yml:279`

### script-injection (severity: high)

Rule (a): step 'Validate Input Configuration for Google' interpolates expressions into the run: script: `if [[ -z ${{ toJSON(inputs.google-auth-credentials) }} && -z "${{ inputs.google-workload-identity-provider }}" ]]` and `${{ inputs.google-service-account }}`.

Locations:

- `action.yml:308`

### script-injection (severity: high)

Rule (a): step 'retrieve cache dir' sets `CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}`, so a workflow-controlled input is expanded straight into the shell, unquoted.

Locations:

- `action.yml:380`

### script-injection (severity: high)

Rule (a): step 'restore-s3-cache' interpolates expressions into run: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"`, `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-download.bash"`.

Locations:

- `action.yml:400`

### script-injection (severity: high)

Rule (a): step 'Setup Checkov' interpolates an expression into run: `pip3 install -U checkov==${{ inputs.checkov-version }}`.

Locations:

- `action.yml:456`

### script-injection (severity: high)

Rule (a): step 'Copy Digger CLI go.sum for cache key' interpolates expressions into run: `if [[ "${{ inputs.local-dev-mode }}" == "true" ]]` and `elif [[ ${{ inputs.ee }} == "true" ]]`.

Locations:

- `action.yml:477`

### script-injection (severity: high)

Rule (a): step 'build and run digger' interpolates expressions into run: `if [[ ${{ inputs.ee }} == "true" ]]` and `if [[ ${{ inputs.fips }} == "true" ]]`.

Locations:

- `action.yml:540`

### script-injection (severity: high)

Rule (a): step 'download, install, and run digger' interpolates expressions into run: `echo "Runner OS: ${{ runner.os }}, Arch: ${{ runner.arch }}, ..."`, `if [[ ${{ inputs.ee }} == "true" ]]`, `if [[ ${{ inputs.fips }} == "true" ]]`, and `echo "2. Binary for ${{ runner.os }}-${{ runner.arch }} might not be available"`.

Locations:

- `action.yml:598`

### script-injection (severity: high)

Rule (a): step 'run digger in local dev mode' interpolates an expression into run: `RAW="${{ inputs.local-dev-cli-path }}"`. Because the value is substituted before the shell runs, the character validation that comes after it cannot stop injection.

Locations:

- `action.yml:688`

### script-injection (severity: high)

Rule (a): step 'save-s3-cache' interpolates expressions into run: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"`, `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-upload.bash"`.

Locations:

- `action.yml:719`

### github-env-injection (severity: high)

Step 'retrieve cache dir' takes CACHE_DIR from inputs.terraform-cache-dir and writes it to $GITHUB_ENV with `echo "TF_PLUGIN_CACHE_DIR=$CACHE_DIR" >> $GITHUB_ENV` (and the same for TG_PROVIDER_CACHE_DIR and TERRAGRUNT_PROVIDER_CACHE_DIR). Newlines are not stripped first with printf '%s' ... | tr -d '\n\r', so a value containing a newline could inject arbitrary environment variables.

Locations:

- `action.yml:383`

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

- `action.yml:456`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-mode }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:477`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:479`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:540`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:545`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:600`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:601`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-cli-path }}" appears directly in run: block of step "run digger in local dev mode"; move to env: map

Locations:

- `action.yml:687`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:718`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-region }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:719`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket-prefix }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:720`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection

**Notes:**

I moved every `${{ }}` expression out of the `run:` scripts in action.yml and into each step's `env:` block. The scripts now read them as quoted environment variables. Steps changed: `digger run`, `Validate Input Configuration for Google`, `retrieve cache dir`, `restore-s3-cache`, `save-s3-cache`, `Setup Checkov`, `Copy Digger CLI go.sum for cache key`, `build and run digger`, `download, install, and run digger` and `run digger in local dev mode`. The two S3 cache steps now use `$GITHUB_ACTION_PATH` instead of the inline `github.action_path`. The `runner.os` and `runner.arch` values now come from `$RUNNER_OS` and `$RUNNER_ARCH`. In `retrieve cache dir`, newlines and carriage returns are stripped from the cache dir before it is written to `$GITHUB_ENV`, which is now quoted. The Google credentials check was `-z <toJSON(...)>`; it is now `-z "$GOOGLE_AUTH_CREDENTIALS"`, which gives the same result. The local dev path check now runs on a value passed through `env:`, so it actually works as a guard. Nothing was run or tested; my only check was a text search of action.yml, which found no expressions left in `run:` scripts.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In the 'run digger in local dev mode' step of action.yml, the unquoted `$BIN` is now `"$BIN"`. The path that realpath resolves (it follows symlinks, so it can contain spaces or glob characters) can no longer be split into several words or expanded as a glob. The binary is still called with no arguments, as upstream did.

