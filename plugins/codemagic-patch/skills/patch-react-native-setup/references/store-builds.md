# Register the React Native store build

Use this workflow in the job that produces the binary submitted to the store. Check `cmpatch binary register --help` in the runner. Registration requires `cmpatch` 0.12.0+ and Patch server 0.12.0+. If the installed CLI lacks the command, report the version gap. A first Staging OTA can still be published without registration.

## Register and wait in CI

Save the exact `.ipa`, `.xcarchive`, `.apk` or `.aab` that will ship. Use the deployment whose key the binary carries. With a signed-in CLI or `CODEMAGIC_PATCH_TOKEN`, this shell step registers the artifact and waits for any delivery changes before the next release.

```bash
set -e
registration=$(cmpatch binary register --artifact "$STORE_ARTIFACT" \
  --deployment-id "$DEPLOYMENT_ID" --yes --format json)
job_release_id=$(jq -r '.job.release_id // empty' <<< "$registration")
if [ -n "$job_release_id" ]; then
  cmpatch release inspect --release-id "$job_release_id" --wait
fi
```

`--dry-run --format json` previews the effect. In a terminal, registration normally previews and asks for confirmation. An unattended registration needs `--yes` to write. Missing consent exits 2 before reading the artifact. Add `--non-interactive` to explicitly disable prompts. Select by ID as above or by `--app <name> --deployment <name>` with `--team` when needed. With `--artifact`, omit `--platform`. The CLI reads the platform from the artifact and uses it to select per-platform project defaults. The binary commands also accept `--app-id` and `--team-id` as alternatives to the names, and `--server-url` and `--token` for connection settings.

- **Register what ships.** Leave `--force` out in a release-only pipeline. A `409 binary-version-conflict` (exit 1) can mean a different registered fingerprint or a different embedded bundle (`registered_embedded_bundle_differs`), even after a JS-only change. Inspect the stored and incoming values. For a platform conflict, check that the deployment belongs to the artifact’s platform. Use `--force --yes` when a build should replace the previous one. A pipeline that deliberately replaces test builds under one version must re-register the exact store submission and compare the build number. For `409 active-release-job`, wait for the active release with `release inspect --release-id <id> --wait` before retrying.
- **Recover a missing fingerprint.** A wired SDK 0.8.0+ build can carry its fingerprint in `CodemagicPatchBuild.json`. With a recordless artifact, supply `--fingerprint <hash>` from the native state that produced it. To compute a fingerprint from that checkout, use `--platform ios|android`, optionally `--project-root` and `--target-binary-version`, in place of `--artifact`. A dirty checkout used for calculation requires `--allow-dirty`. Invalid artifacts, a missing required fingerprint or an unapproved dirty tree exit 3.
- **Check what registration produced.** The JSON contains `binary_version.embedded_package_hash`, `embedded_bundle_size` and `embedded_file_count` on the same record, plus top-level `bundle_reconcile` and `job`. Artifact registration includes the embedded JS bundle by default. `--embedded-bundle off` selects fingerprint-only registration. Replacing an existing embedded bundle with none can also require `--force`. Warnings `embedded_bundle_no_build_record` and `embedded_bundle_not_in_record` mean only the fingerprint was registered. On a server that supports fingerprint registration but lacks embedded bundle support, the default can succeed with `embedded_bundle_not_supported` in `warnings[]`. Explicit `--embedded-bundle on` requires an artifact and fails on that server (exit 1).
- **Verify a mismatch.** `cmpatch fingerprint --artifact "$STORE_ARTIFACT" --format json` reports `buildNumber` (iOS `CFBundleVersion` or Android `versionCode`, or `null` if absent). `cmpatch binary list --deployment-id "$DEPLOYMENT_ID" --format json` shows `binary_versions[]` with `binary_version`, `build_number`, `fingerprint`, `engine`, `source` (`registered` or `inferred`), `registered_by_email` and `current_release`, alongside any registered `embedded_package_hash`.
- **Check release delivery.** For a particular release, `cmpatch release show --release-id <id> --format json` gives `targets[]` with `binary_version`, `resolution_source`, `delivered`, `stored_fingerprint_matches` and `stored_source`. A `fingerprint-disagreement` warning or error can include `stored_source`, `stored_engine` and `release_engine`. If the stored fingerprint is wrong, correct it by registering the store artifact. An override only applies to the release.

## First update from the store build

With SDK 0.9.0+ in the binary and its embedded bundle registered, the device can download its first OTA as a patch. Android packages images as native resources, so the first patch still carries those images in full. `release-react` uses the store build’s Hermes flags and can align bytecode with the registered bundle for the first release of a version and with the previous release thereafter. A deployment switching compiler settings can see a larger patch on the first release after the change. `release-react` and `release create` warn with `embedded_bundle_not_registered` when the target has no registered bundle. Devices can still download the full update.

## Remove a registration

Preview with `cmpatch binary remove --deployment-id "$DEPLOYMENT_ID" --target-binary-version "$VERSION" --dry-run --format json`. Review the delivery changes. Removal also drops the registered embedded bundle, and the next new release for that version can infer a fingerprint again. For unattended removal bound to what was reviewed, check that `binary remove --help` lists `--preview-token`. After approval, use the same selectors with `--yes --preview-token "$PREVIEW_TOKEN"`, passing the exact `preview_token` from the dry run. A stale token returns `409 preview_changed` (exit 1) and preserves the registration. Review a fresh preview before retrying. On CLIs without the flag, use interactive confirmation for that protection.
