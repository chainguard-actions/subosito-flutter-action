<!-- markdownlint-disable -->

# Hardening Report: subosito--flutter-action/v2.24.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **subosito--flutter-action/v2.24.0** was hardened automatically. 12 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Set action inputs' step (id: flutter-action) puts GitHub expressions straight into its run: script: `-n '${{ inputs.flutter-version }}'`, `-f '${{ inputs.flutter-version-file }}'`, `-a '${{ inputs.architecture }}'`, `-k '${{ inputs.cache-key }}'`, `-c '${{ inputs.cache-path }}'`, `-l '${{ inputs.pub-cache-key }}'`, `-d '${{ inputs.pub-cache-path }}'`, `-g '${{ inputs.git-source }}'` and an unquoted `${{ inputs.channel }}`. The single quotes don't help: a value containing a single quote breaks out of them. Fix: move each value into env: and pass it as a double-quoted shell variable.

Locations:

- `action.yaml:109`
- `action.yaml:119`

### script-injection (severity: high)

Rule (a): the 'Run setup script' step puts step outputs straight into its run: script: `-n '${{ steps.flutter-action.outputs.VERSION }}'`, `-a '${{ steps.flutter-action.outputs.ARCHITECTURE }}'`, `-c '${{ steps.flutter-action.outputs.CACHE-PATH }}'`, `-d '${{ steps.flutter-action.outputs.PUB-CACHE-PATH }}'` and an unquoted `${{ steps.flutter-action.outputs.CHANNEL }}`. Some of these outputs come from user inputs. Fix: move each value into env: and pass it as a double-quoted shell variable.

Locations:

- `action.yaml:140`
- `action.yaml:146`

### unpinned-uses (severity: high)

These uses: lines point to a mutable tag instead of a full commit SHA: `uses: actions/cache@v5` (line 123, Cache Flutter) and `uses: actions/cache@v5` (line 130, Cache pub dependencies).

Locations:

- `action.yaml:123`
- `action.yaml:130`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.flutter-version }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:111`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.flutter-version-file }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:112`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.architecture }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:113`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-key }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:114`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cache-path }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:115`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pub-cache-key }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:116`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pub-cache-path }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:117`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.git-source }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:118`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.channel }}" appears directly in run: block of step "Set action inputs"; move to env: map

Locations:

- `action.yml:119`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, static-inline-injection

**Notes:**

Moved all ${{ }} expressions (inputs and step outputs) from run: scripts in the 'Set action inputs' and 'Run setup script' steps into env: blocks and passed them as double-quoted variables; the optional channel positional uses ${VAR:+"$VAR"} so an empty channel produces no argument (setup.sh defaults to stable). Quoted the setup.sh path. Pinned both actions/cache@v5 uses to caa296126883cff596d87d8935842f9db880ef25 # v5.

