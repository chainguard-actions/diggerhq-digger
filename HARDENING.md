<!-- markdownlint-disable -->

# Hardening Report: diggerhq--digger/vtest-token

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **diggerhq--digger/vtest-token** was hardened automatically. 29 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'digger run' puts an expression straight into the run script: `run: echo digger run ${{ inputs.id }}`.

Locations:

- `action.yml:275`

### script-injection (severity: high)

Rule (a): step 'Validate Input Configuration for Google' puts expressions straight into the script: `if [[ -z ${{ toJSON(inputs.google-auth-credentials) }} && -z "${{ inputs.google-workload-identity-provider }}" ]]` and `elif [[ ! -z "${{ inputs.google-workload-identity-provider }}" && -z "${{ inputs.google-service-account }}" ]]`.

Locations:

- `action.yml:304`
- `action.yml:306`

### script-injection (severity: high)

Rule (a): step 'retrieve cache dir' puts an expression straight into the script and leaves it unquoted: `CACHE_DIR=${{ inputs.terraform-cache-dir == '' && format('{0}/cache', github.workspace) || inputs.terraform-cache-dir }}`.

Locations:

- `action.yml:372`

### script-injection (severity: high)

Rule (a): step 'restore-s3-cache' puts expressions straight into the script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-download.bash"`.

Locations:

- `action.yml:392`

### script-injection (severity: high)

Rule (a): step 'Setup Checkov' puts an expression straight into the script: `pip3 install -U checkov==${{ inputs.checkov-version }}`.

Locations:

- `action.yml:448`

### script-injection (severity: high)

Rule (a): step 'Copy Digger CLI go.sum for cache key' puts expressions straight into the script: `if [[ "${{ inputs.local-dev-mode }}" == "true" ]]` and `elif [[ ${{ inputs.ee }} == "true" ]]`. The second one is also unquoted.

Locations:

- `action.yml:469`
- `action.yml:471`

### script-injection (severity: high)

Rule (a): step 'build and run digger' puts expressions straight into the script: `if [[ ${{ inputs.ee }} == "true" ]]` and `if [[ ${{ inputs.fips }} == "true" ]]`.

Locations:

- `action.yml:531`
- `action.yml:536`

### script-injection (severity: high)

Rule (a): step 'download, install, and run digger' puts expressions straight into the script: `echo "Runner OS: ${{ runner.os }}, Arch: ${{ runner.arch }}, ..."`, `if [[ ${{ inputs.ee }} == "true" ]]`, `if [[ ${{ inputs.fips }} == "true" ]]` and `echo "2. Binary for ${{ runner.os }}-${{ runner.arch }} might not be available"`. Pass these through env vars and quote them.

Locations:

- `action.yml:588`
- `action.yml:590`
- `action.yml:591`
- `action.yml:607`

### script-injection (severity: high)

Rule (a): step 'run digger in local dev mode' puts an expression straight into the script: `RAW="${{ inputs.local-dev-cli-path }}"`. Rule (b): the path built from that input is also run unquoted: `$BIN`.

Locations:

- `action.yml:676`
- `action.yml:693`

### script-injection (severity: high)

Rule (a): step 'save-s3-cache' puts expressions straight into the script: `BUCKET="${{ inputs.cache-dependencies-s3-bucket }}"`, `REGION="${{ inputs.cache-dependencies-s3-region }}"`, `PREFIX="${{ inputs.cache-dependencies-s3-bucket-prefix }}"` and `SCRIPT_PATH="${{ github.action_path }}/scripts/s3-cache-upload.bash"`.

Locations:

- `action.yml:707`

### github-env-injection (severity: high)

Step 'retrieve cache dir' sets CACHE_DIR from inputs.terraform-cache-dir and writes it to $GITHUB_ENV with no newline stripping (`printf '%s' ... | tr -d '\n\r'`): `echo "TF_PLUGIN_CACHE_DIR=$CACHE_DIR" >> $GITHUB_ENV`, plus the same for TG_PROVIDER_CACHE_DIR and TERRAGRUNT_PROVIDER_CACHE_DIR. An input containing a newline could add any environment variable for later steps.

Locations:

- `action.yml:375`
- `action.yml:376`
- `action.yml:377`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.id }}" appears directly in run: block of step "digger run ${{github.event.inputs.id}}"; move to env: map

Locations:

- `action.yml:276`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-workload-identity-provider }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:304`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-workload-identity-provider }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:306`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.google-service-account }}" appears directly in run: block of step "Validate Input Configuration for Google"; move to env: map

Locations:

- `action.yml:306`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:392`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-region }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:393`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket-prefix }}" appears directly in run: block of step "restore-s3-cache"; move to env: map

Locations:

- `action.yml:394`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.checkov-version }}" appears directly in run: block of step "Setup Checkov"; move to env: map

Locations:

- `action.yml:448`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-mode }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:469`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "Copy Digger CLI go.sum for cache key"; move to env: map

Locations:

- `action.yml:471`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:531`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "build and run digger"; move to env: map

Locations:

- `action.yml:536`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ee }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:590`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fips }}" appears directly in run: block of step "download, install, and run digger"; move to env: map

Locations:

- `action.yml:591`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.local-dev-cli-path }}" appears directly in run: block of step "run digger in local dev mode"; move to env: map

Locations:

- `action.yml:676`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:707`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-region }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:708`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-dependencies-s3-bucket-prefix }}" appears directly in run: block of step "save-s3-cache"; move to env: map

Locations:

- `action.yml:709`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection

**Notes:**

Moved all ${{ }} expressions out of run: scripts into step env: blocks in action.yml (inputs.id, google inputs, terraform-cache-dir, s3 cache bucket/region/prefix, checkov-version, local-dev-mode, ee, fips, local-dev-cli-path). Replaced github.action_path with $GITHUB_ACTION_PATH and runner.os/arch with $RUNNER_OS/$RUNNER_ARCH. Cache dir is newline-stripped before writing to GITHUB_ENV. $BIN now quoted. github.action_ref uses left as-is (in env, auto-replaced with upstream_ref).

