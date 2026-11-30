# Register the Capacitor store build

In store CI, register the packaged web bundle from the exact `.ipa`, `.xcarchive`, `.apk` or `.aab` that ships. Capacitor registration uses the binary version and embedded web assets. No native fingerprint is required. Check `cmpatch-capacitor binary register --help` in the runner. The documented minimum is CLI 0.5.0 and server 0.12.0. If the installed CLI lacks the command, report the version gap. A first Staging OTA can still be published without registration.

Use a store build made with `@codemagic/capacitor-patch` 0.2.0+ and `npx cap sync`. The SDK writes the build record into the web directory during sync. If the artifact has no record or usable embedded bundle, registration exits 3. Rebuild with the SDK and sync step. Inspect the integration with `cmpatch-capacitor doctor` when the SDK is already present.

## Register and wait in CI

Use the deployment whose key the binary carries. This shell step registers the artifact and waits for any delivery changes before the next release.

```bash
set -e
registration=$(cmpatch-capacitor binary register --artifact "$STORE_ARTIFACT" \
  --deployment-id "$DEPLOYMENT_ID" --yes --format json)
job_release_id=$(jq -r '.job.release_id // empty' <<< "$registration")
if [ -n "$job_release_id" ]; then
  cmpatch-capacitor release inspect --release-id "$job_release_id" --wait
fi
```

Use `--app <name> --deployment <name>` when selecting by name. `--dry-run --format json` previews without writing. A write checks the impact first, including under `--yes`. A terminal normally asks for confirmation. An unattended write requires `--yes`.

- Register store submissions without `--force`. A `409 binary-version-conflict` with `registered_embedded_bundle_differs` means a different web bundle is already registered for that version. Use `--force --yes` only for an intentional replacement. If a pipeline replaces test builds under one version, register the exact store artifact again at submission. A platform conflict needs the deployment for the correct platform. An older server that lacks embedded bundle support requires an upgrade (exit 1).
- Verify the registered version, build number and embedded hash with `cmpatch-capacitor binary list --deployment-id "$DEPLOYMENT_ID" --format json`. A device on the matching store build can receive its first OTA as a patch from those assets. If the target version has no registered embedded bundle, `release create` warns with `embedded_bundle_not_registered`. Full-bundle delivery still works.

## Remove a registration

Preview with `cmpatch-capacitor binary remove --deployment-id "$DEPLOYMENT_ID" --target-binary-version "$VERSION" --dry-run --format json`. Review how delivery would change for that version. For unattended removal bound to what was reviewed, check that `binary remove --help` lists `--preview-token`. After approval, pass the same selectors and `--yes --preview-token "$PREVIEW_TOKEN"`, using the exact `preview_token` from the dry run. A stale token returns `409 preview_changed` (exit 1) and preserves the registration. Review a fresh preview before retrying. On CLIs without the flag, use interactive confirmation for that protection.

`binary remove` removes one version’s entry and its embedded bundle. `deployment clear` also deletes release history, registrations and embedded bundles across the entire deployment.
