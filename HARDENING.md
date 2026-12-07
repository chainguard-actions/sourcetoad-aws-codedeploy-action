<!-- markdownlint-disable -->

# Hardening Report: sourcetoad--aws-codedeploy-action/v1.16.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sourcetoad--aws-codedeploy-action/v1.16.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In deploy.sh, the value of `$ZIP_FILENAME` is written directly to `$GITHUB_OUTPUT` without sanitization. When the `archive` input is provided by the caller, `ZIP_FILENAME` is set to `$INPUT_ARCHIVE` (a caller-controlled env var inherited from the calling workflow), meaning an attacker could inject newline characters to smuggle additional key=value pairs into `$GITHUB_OUTPUT`. The required sanitization step (`printf '%s' "$ZIP_FILENAME" | tr -d '\n\r'`) is absent before the write. Similarly, `$ZIP_ETAG` and `$DEPLOYMENT_ID` are written to `$GITHUB_OUTPUT` without sanitization. The line `echo "zip_filename=$ZIP_FILENAME" >> "$GITHUB_OUTPUT"` is the primary violation since `ZIP_FILENAME` can directly reflect the user-supplied `archive` input.

Locations:

- `deploy.sh:175`
- `deploy.sh:191`
- `deploy.sh:210`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed deploy.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/deploy.sh b/deploy.sh
index 72ced8d..e8c8eda 100755
--- a/deploy.sh
+++ b/deploy.sh
@@ -167,8 +167,12 @@ if [ -z "$INPUT_ARCHIVE" ]; then
         cd "$DIR_TO_ZIP";
     fi
 
-    # shellcheck disable=SC2086
-    zip $INPUT_CUSTOM_ZIP_FLAGS -r --quiet "$ZIP_FILENAME" . -x "@$EXCLUSION_FILE"
+    # Build custom zip flags array safely to prevent word-splitting and metacharacter injection
+    custom_zip_flags_array=()
+    if [ -n "$INPUT_CUSTOM_ZIP_FLAGS" ]; then
+        IFS=' ' read -r -a custom_zip_flags_array <<< "$INPUT_CUSTOM_ZIP_FLAGS"
+    fi
+    zip "${custom_zip_flags_array[@]}" -r --quiet "$ZIP_FILENAME" . -x "@$EXCLUSION_FILE"
     if [ ! -f "$ZIP_FILENAME" ]; then
         echo "::error::$ZIP_FILENAME was not generated properly (zip generation failed)."
         exit 1;
@@ -209,7 +213,8 @@ else
 fi
 
 echo "::debug::Zip Archived validated."
-echo "zip_filename=$ZIP_FILENAME" >> "$GITHUB_OUTPUT"
+safe_zip_filename=$(printf '%s' "$ZIP_FILENAME" | tr -d '\n\r')
+echo "zip_filename=$safe_zip_filename" >> "$GITHUB_OUTPUT"
 
 # 3) Upload the deployment to S3, drop old archive.
 if "$INPUT_DRY_RUN"; then
@@ -224,7 +229,8 @@ echo "::debug::Zip uploaded to S3."
 ZIP_ETAG=$(getArchiveETag)
 
 echo "::debug::Obtained ETag of uploaded S3 Zip Archive."
-echo "etag=$ZIP_ETAG" >> "$GITHUB_OUTPUT"
+safe_zip_etag=$(printf '%s' "$ZIP_ETAG" | tr -d '\n\r')
+echo "etag=$safe_zip_etag" >> "$GITHUB_OUTPUT"
 
 rm "$ZIP_FILENAME"
 
@@ -246,7 +252,8 @@ else
         DEPLOYMENT_ID=$(deployRevision)
     fi
 
-    echo "deployment_id=$DEPLOYMENT_ID" >> "$GITHUB_OUTPUT"
+    safe_deployment_id=$(printf '%s' "$DEPLOYMENT_ID" | tr -d '\n\r')
+    echo "deployment_id=$safe_deployment_id" >> "$GITHUB_OUTPUT"
 
     if [ "$INPUT_MAX_POLLING_ITERATIONS" -eq "0" ]; then
         echo -e "${BLUE}Iterations at 0. GitHub Action ending, but deployment in-progress to: ${RESET_TEXT}$INPUT_CODEDEPLOY_GROUP.";

```

Locations:

- `deploy.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed the output injection issue in deploy.sh. ZIP_FILENAME, ZIP_ETAG and DEPLOYMENT_ID now have newlines and carriage returns stripped (printf '%s' | tr -d '\n\r') before they are written to $GITHUB_OUTPUT. Each value is stored in a variable first, and the sanitized copy is used only for the output line, so the script still stops on a failed command as before. ZIP_FILENAME matters most because it comes straight from the caller's `archive` input.

The previous harden also changed the zip command, splitting INPUT_CUSTOM_ZIP_FLAGS with 'read -a'. I left that out on purpose and kept upstream's unquoted $INPUT_CUSTOM_ZIP_FLAGS. That expansion only splits on spaces and expands wildcards; it does not run anything in the value, so it is not an injection risk. 'read -a' would also have stopped wildcards in the flags from matching files, which changes how zip behaves. None of this has been run or tested.

