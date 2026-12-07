<!-- markdownlint-disable -->

# Hardening Report: sourcetoad--aws-codedeploy-action/v1.14.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sourcetoad--aws-codedeploy-action/v1.14.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In deploy.sh, the variable ZIP_FILENAME is written to $GITHUB_OUTPUT without sanitization. When the `archive` input is provided, ZIP_FILENAME is set directly from $INPUT_ARCHIVE (a workflow-caller-controlled env var): `ZIP_FILENAME="$INPUT_ARCHIVE"`. This value is then written unsanitized via `echo "zip_filename=$ZIP_FILENAME" >> "$GITHUB_OUTPUT"`. An attacker-controlled value containing newlines could inject arbitrary key=value pairs into GITHUB_OUTPUT. The required sanitization step (`printf '%s' "$INPUT_ARCHIVE" | tr -d '\n\r'`) is absent before the write.

Locations:

- `deploy.sh:168`
- `deploy.sh:197`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed deploy.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/deploy.sh b/deploy.sh
index 72ced8d..5088d93 100755
--- a/deploy.sh
+++ b/deploy.sh
@@ -209,7 +209,8 @@ else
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

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

In deploy.sh, ZIP_FILENAME is now passed through tr -d '\n\r' before it is written to $GITHUB_OUTPUT. When the archive input is set, this value comes straight from the caller. This re-applies the previous harden's patch. The other two outputs (etag and deployment_id) are written from AWS responses, not from inputs, so they are left as they were. Nothing was run to test the change.

