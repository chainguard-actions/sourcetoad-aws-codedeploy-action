<!-- markdownlint-disable -->

# Hardening Report: sourcetoad--aws-codedeploy-action/v1.15.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sourcetoad--aws-codedeploy-action/v1.15.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

deploy.sh (the Docker entrypoint) writes ZIP_FILENAME to $GITHUB_OUTPUT without sanitising it first: `echo "zip_filename=$ZIP_FILENAME" >> "$GITHUB_OUTPUT"`. When the `archive` input is set, ZIP_FILENAME comes straight from INPUT_ARCHIVE, which the calling workflow controls. A value containing a newline can add extra outputs. Fix: strip CR/LF just before the write, e.g. `safe=$(printf '%s' "$ZIP_FILENAME" | tr -d '\n\r'); echo "zip_filename=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `deploy.sh:212`

### script-injection (severity: high)

Rule (b): deploy.sh runs the `codedeploy_register_only` input as a shell command, unquoted: `if $INPUT_CODEDEPLOY_REGISTER_ONLY; then`. The workflow-controlled value is split into words and run as a command, so anything other than true/false runs an arbitrary program. Fix: compare it as a string, e.g. `if [ "$INPUT_CODEDEPLOY_REGISTER_ONLY" = "true" ]; then`.

Locations:

- `deploy.sh:237`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed deploy.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/deploy.sh b/deploy.sh
index 72ced8d..4368805 100755
--- a/deploy.sh
+++ b/deploy.sh
@@ -167,8 +167,11 @@ if [ -z "$INPUT_ARCHIVE" ]; then
         cd "$DIR_TO_ZIP";
     fi
 
-    # shellcheck disable=SC2086
-    zip $INPUT_CUSTOM_ZIP_FLAGS -r --quiet "$ZIP_FILENAME" . -x "@$EXCLUSION_FILE"
+    custom_zip_flags=()
+    if [ -n "$INPUT_CUSTOM_ZIP_FLAGS" ]; then
+        read -ra custom_zip_flags <<< "$INPUT_CUSTOM_ZIP_FLAGS"
+    fi
+    zip "${custom_zip_flags[@]}" -r --quiet "$ZIP_FILENAME" . -x "@$EXCLUSION_FILE"
     if [ ! -f "$ZIP_FILENAME" ]; then
         echo "::error::$ZIP_FILENAME was not generated properly (zip generation failed)."
         exit 1;
@@ -209,7 +212,8 @@ else
 fi
 
 echo "::debug::Zip Archived validated."
-echo "zip_filename=$ZIP_FILENAME" >> "$GITHUB_OUTPUT"
+safe_zip_filename=$(printf '%s' "$ZIP_FILENAME" | tr -d '\n\r')
+echo "zip_filename=$safe_zip_filename" >> "$GITHUB_OUTPUT"
 
 # 3) Upload the deployment to S3, drop old archive.
 if "$INPUT_DRY_RUN"; then

```

Locations:

- `deploy.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, prior-fix

**Notes:**

All changes are in deploy.sh.

- github-env-injection: CR and LF are now stripped from ZIP_FILENAME before it is written to $GITHUB_OUTPUT.
- script-injection: `if $INPUT_CODEDEPLOY_REGISTER_ONLY` is now a string comparison against "true". I made the same change to `if "$INPUT_DRY_RUN"`, which had the same problem: the input value was run as a command. Both inputs default to 'false', so true and false behave as before.
- prior-fix: I re-applied the $GITHUB_OUTPUT sanitising from the previous harden. I did not re-apply its rewrite of `zip $INPUT_CUSTOM_ZIP_FLAGS` to `read -ra`. Upstream's unquoted expansion splits on whitespace and expands globs without running anything in the value, so it is not an injection risk. `read -ra` would stop glob patterns in the flags from expanding, which changes what the action does. I left upstream's form as it was.

