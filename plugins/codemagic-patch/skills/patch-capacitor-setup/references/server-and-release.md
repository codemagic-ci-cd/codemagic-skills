# Server side and releases with `cmpatch-capacitor`

Capacitor apps use their own CLI, `cmpatch-capacitor` (`npm install -g @codemagic/capacitor-patch-cli`, Node.js 20.19+ or 22.12+). It is a 0.x release; check `cmpatch-capacitor <command> --help` and the `cmpatch-capacitor` section of the [CLI reference](https://patch.codemagic.io/docs/reference/cli-reference.md). Use `cmpatch` (the React Native CLI) only to run a server (`cmpatch selfhost …`); the two CLIs keep separate sign-ins.

## No project file

There is no `init`, `context` or `codemagic-patch.config.json`. Every command takes:

- **the server**: `--server-url`, `CODEMAGIC_PATCH_SERVER_URL`, or a stored default (`cmpatch-capacitor config set --server-url <url>`). `login` does not store one.
- **the app and deployment**: `--app <name>` (looks up Capacitor apps only) and `--deployment <name>`, or `--app-id` / `--deployment-id` / `--release-id`, which skip the lookup and suit CI.

Output is JSON when stdout is piped, or with `--format json`. Commands that change what devices receive prompt in a terminal. With `--format json`, without a TTY, or with `CI` set, they fail unless you pass `--yes`.

## Sign in

Use the API URL from step 2 as `<api-url>` and reuse the user's CLI session for that server if they already signed in.

- `cmpatch-capacitor login --server-url <api-url>` opens the browser. The user finishes the sign-in. `--no-browser` prints the URL instead.
- Unattended, or with a token the user provides: `CODEMAGIC_PATCH_TOKEN`.
- `cmpatch-capacitor whoami` confirms it.

## Create the apps and read the values the binary needs

```bash
cmpatch-capacitor app create --name <Name>-iOS
cmpatch-capacitor app create --name <Name>-Android
cmpatch-capacitor deployment list --app <Name>-iOS --format json       # deployment keys
cmpatch-capacitor deployment list --app <Name>-Android --format json
```

- Each new app gets `Staging` and `Production` deployments.
- Apps created as React Native apps (for example with `cmpatch init`) do not show up here.
- **Download base URL:** the server's exact `PUBLIC_BASE_URL`. Do not derive it from the API URL. Reuse `urls.download_base` from `patch-init-team` if available. Otherwise take it from the installer's output or the deployment's SDK configuration panel in the dashboard. `cmpatch-capacitor` has no command that prints it. `cmpatch context --remote` (the React Native CLI) does, but it needs its own `cmpatch login`, or `CODEMAGIC_PATCH_TOKEN` and a server URL.

## Publish a release

Build the web app first; the CLI does not run the build. Then, from the app root:

```bash
cmpatch-capacitor release create --bundle-path <webDir> --app <Name>-iOS --deployment Staging \
  --target-binary-version <installed iOS version> --dry-run
cmpatch-capacitor release create --bundle-path <webDir> --app <Name>-iOS --deployment Staging \
  --target-binary-version <installed iOS version> --release-notes "<what changed>" --yes
cmpatch-capacitor release inspect --app <Name>-iOS --deployment Staging --label <label> --wait
```

Repeat with the Android app and the installed Android version.

If the installed CLI lists `release check` in its help, run `cmpatch-capacitor release check --app <Name>-iOS --deployment Staging --target-binary-version <installed iOS version> --format json` before archiving. It needs no bundle and checks eligibility, signing requirements and deployment gates; duplicates remain unchecked. Exit `0` means `eligible: true`, so also inspect `can_deploy` before publishing. Capacitor does not support `--native-only`. An older server without the endpoint returns an upgrade hint.

On CLI versions with release preview, release `--dry-run` adds `serverCheck` to JSON and checks the archived package for duplicates. Credentials make it contact the server, and network/server errors fail the command. Deployment blockers return exit `1`. `--deployment-id --dry-run` without credentials stays offline (`no_credentials`); an older server reports `unsupported_server` and checks the available deployment gates. A skipped server check is not evidence that the release can be deployed. Preview results do not reserve deployment state: the upload checks it again.

- **Code signing:** when the app enforces it (`publicKey` in the config, or the app's `--require-code-signing` setting), add `--private-key-path <pem>`. Devices reject unsigned releases then.
- **`--bundle-path`** is the `webDir` directory (or a ZIP of its contents) with `index.html` at its top level. The CLI checks this, and refuses a top-level `node_modules`, symlinks and over-long paths.
- **`--target-binary-version`** is required and must equal the installed app's `CFBundleShortVersionString` / `versionName` exactly. Ranges are rejected, and a release cannot be retargeted later. See [Binary version compatibility](https://patch.codemagic.io/docs/using-patch/binary-version-capacitor.md).
- Devices receive a release only after processing: wait for `inspect --wait` to report it as processed.
- **Exit codes:**
  - `2`: usage error (including a bundle the CLI refuses), missing `--yes`, or not signed in;
  - `3`: an invalid `--target-binary-version`, processing failed or timed out, or the stored sign-in expired;
  - `1`: server or runtime error, a declined prompt, a failed doctor check, or a blocked release check/dry run;
  - `4`: account disabled.

For store submissions, [register the packaged web bundle](store-builds.md). The guide covers the SDK build record, CI ordering, the first OTA patch and removal.

## Afterwards

- `cmpatch-capacitor release metrics --app <app> --deployment Staging --label <label>` shows adoption per release.
- With `--format json`, `release.metrics.failure_subtype_unspecified_counts` gives the number of failures without a subtype for each reason with a positive count. A missing field means the server predates these counts.
- On Codemagic-hosted Patch, if the installed CLI lists `deployment monthly-active-devices` in its help, run `cmpatch-capacitor deployment monthly-active-devices --deployment-id <id> --format json` for monthly estimates of devices running an OTA release. `data_through` is the last UTC day counted.
- `cmpatch-capacitor doctor` and `--verify-delivery`: see [troubleshooting.md](troubleshooting.md).
- Promotion, rollout, rollback: [Releasing updates](https://patch.codemagic.io/docs/using-patch/releasing-updates.md), [Production control](https://patch.codemagic.io/docs/using-patch/production-control.md). Each production change needs the user’s go-ahead. Before rolling back, run `cmpatch-capacitor release rollback --deployment-id <id> --dry-run --format json`. The default target is the previous published release for the same explicit binary version. Show the target label and binary version to the user. With approval, execute with `--expected-target-release-id <target.id> --yes` and the same deployment and label selection.
