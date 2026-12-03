<!-- markdownlint-disable -->

# Hardening Report: diggerhq--digger/v0.6.147

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **diggerhq--digger/v0.6.147** was hardened automatically. 29 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'retrieve cache dir' writes a value built from inputs.terraform-cache-dir straight into $GITHUB_ENV with no sanitization: CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}, then echo "TF_PLUGIN_CACHE_DIR=$CACHE_DIR" >> $GITHUB_ENV (also TG_PROVIDER_CACHE_DIR and TERRAGRUNT_PROVIDER_CACHE_DIR). A value containing a newline can inject extra environment variables. Fix: pass the input through env:, run safe=$(printf '%s' "$CACHE_DIR" | tr -d '\n\r') before writing, and quote "$GITHUB_ENV".

Locations:

- `action.yml:380`
- `action.yml:383`

### script-injection (severity: high)

Rule (a): step 'digger run' puts an expression directly into run: `run: echo digger run ${{ inputs.id }}`.

Locations:

- `action.yml:279`

### script-injection (severity: high)

Rule (a): step 'Validate Input Configuration for Google' puts expressions directly into the script: `if [[ -z ${{ toJSON(inputs.google-auth-credentials) }} && -z "${{ inputs.google-workload-identity-provider }}" ]]` and `elif [[ ! -z "${{ inputs.google-workload-identity-provider }}" && -z "${{ inputs.google-service-account }}" ]]`.

Locations:

- `action.yml:308`
- `action.yml:310`

### script-injection (severity: high)

Rule (a): step 'retrieve cache dir' puts an expression directly into the script: `CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}` (also unquoted).

Locations:

- `action.yml:380`

### script-injection (severity: high)

Rule (a): step 'restore-s3-cache' puts expressions directly into the script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"`, `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-download.bash"`.

Locations:

- `action.yml:400`

### script-injection (severity: high)

Rule (a): step 'Setup Checkov' puts an expression directly into the script: `pip3 install -U checkov==${{ inputs.checkov-version }}`.

Locations:

- `action.yml:456`

### script-injection (severity: high)

Rule (a): step 'Copy Digger CLI go.sum for cache key' puts expressions directly into the script: `if [[ "${{ inputs.local-dev-mode }}" == "true" ]]` and `elif [[ ${{ inputs.ee }} == "true" ]]`.

Locations:

- `action.yml:477`
- `action.yml:479`

### script-injection (severity: high)

Rule (a): step 'build and run digger' puts expressions directly into the script: `if [[ ${{ inputs.ee }} == "true" ]]` and `if [[ ${{ inputs.fips }} == "true" ]]`.

Locations:

- `action.yml:540`
- `action.yml:545`

### script-injection (severity: high)

Rule (a): step 'download, install, and run digger' puts expressions directly into the script: `echo "Runner OS: ${{ runner.os }}, Arch: ${{ runner.arch }}, ..."`, `if [[ ${{ inputs.ee }} == "true" ]]`, `if [[ ${{ inputs.fips }} == "true" ]]`, `echo "2. Binary for ${{ runner.os }}-${{ runner.arch }} might not be available"`.

Locations:

- `action.yml:598`
- `action.yml:600`
- `action.yml:601`
- `action.yml:617`

### script-injection (severity: high)

Rule (a): step 'run digger in local dev mode' puts an expression directly into the script: `RAW="${{ inputs.local-dev-cli-path }}"`. The character check that follows runs too late, because template substitution happens before the shell starts.

Locations:

- `action.yml:687`

### script-injection (severity: high)

Rule (a): step 'save-s3-cache' puts expressions directly into the script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"`, `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-upload.bash"`.

Locations:

- `action.yml:718`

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

**Fixes applied:** github-env-injection, script-injection, static-inline-injection

**Notes:**

action.yml: moved every ${{ }} expression out of the run: scripts and into each step's env: block. The affected steps are digger run, Google validation, retrieve cache dir, restore/save-s3-cache, Setup Checkov, the go.sum copy step, build and run digger, download/install/run digger and local dev mode. The scripts now read these as quoted shell variables. runner.os and runner.arch became the built-in $RUNNER_OS and $RUNNER_ARCH, and github.action_path became $GITHUB_ACTION_PATH. In 'retrieve cache dir', the cache-dir value now has newlines stripped (tr -d '\n\r') before it is written to the quoted "$GITHUB_ENV". The local-dev-cli-path input now arrives through env, so its existing character check sees the raw value before anything can run. The fallback for the prebuilt binary download changed from github.action_ref to the upstream tag 'v0.6.147', because the mirror's ref would point at a release that doesn't exist. I did not run the edited action. One leftover: the 'Determine binary mode' step still reads github.action_ref through env, unchanged. That is expected to be swapped for the upstream ref automatically after this pass. If it isn't, a mirror commit ref will build digger from source instead of downloading the release binary.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In the 'run digger in local dev mode' step of action.yml, the binary path was run unquoted as $BIN. It is now quoted as "$BIN", so a path that realpath resolves to one containing spaces or glob characters runs as a single word. Nothing else was changed.

