<!-- markdownlint-disable -->

# Hardening Report: diggerhq--digger/v0.6.149

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **diggerhq--digger/v0.6.149** was hardened automatically. 29 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): an expression is placed straight into a run: script in the 'digger run' step: `run: echo digger run ${{ inputs.id }}`. A crafted input can inject shell commands.

Locations:

- `action.yml:279`

### script-injection (severity: high)

Rule (a): the 'Validate Input Configuration for Google' step places inputs straight into its run: script: `if [[ -z ${{ toJSON(inputs.google-auth-credentials) }} && -z "${{ inputs.google-workload-identity-provider }}" ]]` and `"${{ inputs.google-service-account }}"`.

Locations:

- `action.yml:308`

### script-injection (severity: high)

Rule (a): the 'retrieve cache dir' step places an expression straight into its run: script: `CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}`. The expansion is also unquoted.

Locations:

- `action.yml:381`

### script-injection (severity: high)

Rule (a): the 'restore-s3-cache' step places expressions straight into its run: script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-download.bash"`.

Locations:

- `action.yml:401`

### script-injection (severity: high)

Rule (a): the 'Setup Checkov' step places an input straight into its run: script: `pip3 install -U checkov==${{ inputs.checkov-version }}`.

Locations:

- `action.yml:457`

### script-injection (severity: high)

Rule (a): the 'Copy Digger CLI go.sum for cache key' step places inputs straight into its run: script: `if [[ "${{ inputs.local-dev-mode }}" == "true" ]]` and `elif [[ ${{ inputs.ee }} == "true" ]]`.

Locations:

- `action.yml:478`

### script-injection (severity: high)

Rule (a): the 'build and run digger' step places inputs straight into its run: script: `if [[ ${{ inputs.ee }} == "true" ]]` and `if [[ ${{ inputs.fips }} == "true" ]]`.

Locations:

- `action.yml:541`

### script-injection (severity: high)

Rule (a): the 'download, install, and run digger' step places expressions straight into its run: script: `echo "Runner OS: ${{ runner.os }}, Arch: ${{ runner.arch }}..."`, `if [[ ${{ inputs.ee }} == "true" ]]`, `if [[ ${{ inputs.fips }} == "true" ]]` and `echo "2. Binary for ${{ runner.os }}-${{ runner.arch }}..."`.

Locations:

- `action.yml:598`

### script-injection (severity: high)

Rule (a): the 'run digger in local dev mode' step places an input straight into its run: script: `RAW="${{ inputs.local-dev-cli-path }}"`. The validation that follows runs too late, because the expression is substituted into the script before the shell starts.

Locations:

- `action.yml:687`

### script-injection (severity: high)

Rule (a): the 'save-s3-cache' step places expressions straight into its run: script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-upload.bash"`.

Locations:

- `action.yml:718`

### github-env-injection (severity: high)

The 'retrieve cache dir' step builds CACHE_DIR from inputs.terraform-cache-dir and writes it to $GITHUB_ENV without the `printf '%s' ... | tr -d '\n\r'` sanitization: `echo "TF_PLUGIN_CACHE_DIR=$CACHE_DIR" >> $GITHUB_ENV`, plus the same pattern for TG_PROVIDER_CACHE_DIR and TERRAGRUNT_PROVIDER_CACHE_DIR. A value containing a newline can set arbitrary environment variables for later steps.

Locations:

- `action.yml:384`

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

I moved every ${{ }} expression out of the run: scripts in action.yml and into each step's env: block, then referenced them as quoted shell variables. The steps changed are: digger run id, the Google input validation, retrieve cache dir, restore- and save-s3-cache, Checkov version, the go.sum copy, and the build, prebuilt and local-dev digger runs. In the two S3 cache steps, the inline github.action_path is now $GITHUB_ACTION_PATH. The runner.os and runner.arch expressions are now $RUNNER_OS and $RUNNER_ARCH. In the retrieve cache dir step, the cache-dir value now passes through printf '%s' | tr -d '\n\r' before it is written to $GITHUB_ENV, and $GITHUB_ENV is quoted. Nothing was run or tested. I checked by searching action.yml: the only expressions still in quotes are in 'with:' blocks, which are not shell scripts. github.action_ref expressions in the env blocks were left alone, since they get replaced with the upstream ref automatically.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In the 'run digger in local dev mode' step of action.yml, I changed the unquoted `$BIN` to `"$BIN"`. The path comes from realpath, which follows symlinks, so it could contain spaces or glob characters the earlier character check never saw. Quoted, the shell can no longer split or glob-expand it. Nothing else changed: BIN only ever holds a single executable path, so quoting it doesn't change how the step runs.

