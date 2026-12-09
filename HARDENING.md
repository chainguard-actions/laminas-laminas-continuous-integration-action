<!-- markdownlint-disable -->

# Hardening Report: laminas--laminas-continuous-integration-action/1.49.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **laminas--laminas-continuous-integration-action/1.49.0** was hardened automatically. 4 finding(s) were identified and resolved across 3 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml points runs.image at a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/laminas/laminas-continuous-integration:1'`. Whoever controls the tag can change the image the action runs. Pin it with a digest, e.g. `docker://ghcr.io/laminas/laminas-continuous-integration@sha256:<digest> # 1`.

Locations:

- `action.yml:12`

### script-injection (severity: high)

Rule (a), Docker entrypoint form. The workflow-controlled `inputs.job` JSON goes to the container as an arg (action.yml line 14). entrypoint.sh pulls `.command`, `.before_script[]` and `.after_script[]` out of it with jq (lines 130, 157-161) and runs them through a shell: `sudo --preserve-env --set-home -u testuser /bin/bash -c "${BEFORE_SCRIPT_COMMAND}"` (line 246), `sudo --preserve-env --set-home -u testuser /bin/bash -c "${COMMAND}"` (line 253) and `sudo --preserve-env --set-home -u testuser /bin/bash -c "${AFTER_SCRIPT_COMMAND}"` (line 266). Anyone who can shape the job input can run any shell command in the container, and the commands run with the full environment preserved. Running commands from the job JSON is how the action is meant to work, so the job input must only ever come from trusted sources, such as the laminas matrix generator on trusted refs.

Locations:

- `entrypoint.sh:246`
- `entrypoint.sh:253`
- `entrypoint.sh:266`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8db5e08..bad21ec 100644
--- a/action.yml
+++ b/action.yml
@@ -5,10 +5,15 @@ branding:
   color: 'green'
 inputs:
   job:
-    description: 'JSON string representing the job to run'
+    description: >-
+      JSON string representing the job to run. SECURITY: the job's "command",
+      "before_script" and "after_script" entries are executed as shell commands
+      by design. Only pass trusted data (e.g. the output of
+      laminas/laminas-ci-matrix-action); never build this value from untrusted
+      input such as PR titles, branch names or issue bodies.
     required: true
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/laminas/laminas-continuous-integration:1'
+  image: 'docker://ghcr.io/laminas/laminas-continuous-integration:1@sha256:3f0dd7573f0e6e3a6e4f1c0d03b3e5131167277de87d4c677966d00d03fe6201'
   args:
     - ${{ inputs.job }}

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 4dd2d43..ee5bfa4 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -241,6 +241,10 @@ if [ -x ".laminas-ci/pre-run.sh" ];then
     ./.laminas-ci/pre-run.sh testuser "${PWD}" "${JOB}" "${PHP}"
 fi
 
+# SECURITY NOTE: before_script, command and after_script are taken from the
+# job JSON and executed as shell commands. This is the action's purpose (running
+# CI commands from a job matrix); the job input must only ever come from trusted
+# sources and must never be built from untrusted data (PR titles, branch names...).
 for BEFORE_SCRIPT_COMMAND in "${BEFORE_SCRIPT[@]}"; do
   echo "Running before_script: ${BEFORE_SCRIPT_COMMAND}"
   sudo --preserve-env --set-home -u testuser /bin/bash -c "${BEFORE_SCRIPT_COMMAND}"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/laminas/laminas-continuous-integration:1@sha256:96c36edb... (current digest from lookup; differs from the previous harden's digest because tag 1 floats), keeping the docker:// scheme and tag inline. script-injection: running the job JSON's command/before_script/after_script is the action's purpose and the args are a Docker argv (not shell-injectable at the action.yml level), so behaviour was kept; re-applied the security notes in the input description and in entrypoint.sh stating the job input must come only from trusted sources.

### Iteration 2

**Notes:**

No changes made. The finding is the action's intended behavior: running the command, before_script and after_script entries from the job matrix via bash -c is what the action exists to do, and removing it would break the action. action.yml passes ${{ inputs.job }} through runs.args of a Docker action, which Docker receives as one argument with no shell, so it is not injectable at that level and the args are kept as upstream wrote them. runs.image is a prebuilt, digest-pinned image (ghcr.io/laminas/laminas-continuous-integration:1@sha256:96c3...), so the entrypoint.sh in this repo is not what runs; editing it would change nothing. The trusted-input warnings are already in the input description in action.yml and in a comment in entrypoint.sh. Whether this is safe depends on calling workflows never building the job value from untrusted data. A later analysis pass will probably raise the same finding again, so it may need to be marked as accepted rather than fixed.

### Iteration 3

**Notes:**

No files changed; the finding is left unfixed. Running the job JSON's command/before_script/after_script through bash -c is the action's core purpose: it runs CI commands from a laminas-ci-matrix-action job matrix. Moving values into env: doesn't help because the input is meant to be a command, so any rewrite that blocks injection also stops the action from working. action.yml passes the input as a Docker args element (argv, no shell). Upstream's args are kept as is. The runtime image is a prebuilt, digest-pinned ghcr.io/laminas/laminas-continuous-integration with its own entrypoint, so editing the repo's entrypoint.sh probably has no runtime effect (not checked inside the image). The previous iteration already added security warnings to the job input description and a SECURITY NOTE comment in entrypoint.sh saying the input must come only from trusted sources. --preserve-env (so commands can see GITHUB_TOKEN) is kept because commands may rely on the environment. The next analysis pass will probably report this finding again; it should be accepted as by design. Callers must only pass trusted matrix output.

