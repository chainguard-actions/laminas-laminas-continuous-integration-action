<!-- markdownlint-disable -->

# Hardening Report: laminas--laminas-continuous-integration-action/1.47.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **laminas--laminas-continuous-integration-action/1.47.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/laminas/laminas-continuous-integration:1'`. Pin it to a digest, for example `docker://ghcr.io/laminas/laminas-continuous-integration@sha256:<digest> # 1`.

Locations:

- `action.yml:12`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8db5e08..55a5eda 100644
--- a/action.yml
+++ b/action.yml
@@ -9,6 +9,6 @@ inputs:
     required: true
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/laminas/laminas-continuous-integration:1'
+  image: 'docker://ghcr.io/laminas/laminas-continuous-integration:1@sha256:0e10b98519eff57185315b132441fe5964a8064983611d95577593da3b4b1166'
   args:
     - ${{ inputs.job }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to its digest, ghcr.io/laminas/laminas-continuous-integration:1@sha256:96c36edb2cc8a4a9069017e63418ca444351c2d83065ba0054dcafe2cd7592fa. I kept the docker:// scheme and the :1 tag in the reference. The digest is the one the :1 tag points to now, which is different from the digest the previous harden used. I left args (${{ inputs.job }}) unchanged: a Docker action gets args as an argv list without a shell, so it can't be injected.

