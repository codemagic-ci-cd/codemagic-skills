---
name: patch-init-team
description: Create a team on Codemagic-hosted Patch from the terminal and guide the user through sign-in to activate ownership. Use only when the user explicitly wants to create a new hosted Patch team or workspace, including for a trial. For app setup with an existing team or an undecided user, use patch-react-native-setup or patch-capacitor-setup.
license: MIT
compatibility: Needs network access to onboarding.codemagicpatch.dev and the hosted Patch API, curl or another HTTP client, and the cmpatch (or cmpatch-capacitor) CLI to sign in. Node.js 20.19+ or 22.12+ for the CLI.
---

# Create a team on Codemagic-hosted Patch

Codemagic hosts a Patch server for teams that do not want to run their own ([Hosted by Codemagic](https://patch.codemagic.io/docs/introduction/pricing.md#hosted-by-codemagic)). A team owns its apps, deployments and releases there. Signing up takes two steps:

1. One public HTTP request creates the team and an owner invitation for an email address. It needs no account, token or cookie.
2. The user signs in with the GitHub, Bitbucket or GitLab account that has that email verified. The sign-in turns the invitation into ownership.

The sign-up form on the Patch website sends the same request. You send it for the user, so they never leave the terminal; their only manual step is confirming the sign-in in the browser. A team is created once, so there is no `cmpatch` command for it: you send the request yourself, as below.

## Ground rules

1. **One request, after the user agrees.** Show the team name and owner email and send the request only once the user confirms them. The request is not idempotent: never retry it on your own. After a network failure or a `5xx` the team may already exist. Do not send it again; point the user to [Patch support](https://patch.codemagic.io/docs/introduction/support.md).
2. **The email decides who becomes owner.** It must be a verified email on the sign-in account the user will use. Ask the user for it. Do not take it from `git config user.email`, which is often a no-reply or work address that is not on their GitHub, Bitbucket or GitLab account.
3. **Signing in stays with the person.** `cmpatch login` opens a browser for OAuth consent. Start it, ask the user to finish it, then work from the stored session.
4. **Send only the documented body.** No `Authorization`, cookie or `Origin` header. A request with an `Origin` other than the Patch website's is refused.
5. **Never print, commit or paste secrets**, such as personal access tokens (`cm_pat_…`). The sign-up itself involves none.

## Workflow

Copy this checklist and keep it updated:

```text
- [ ] 1. Check that a new hosted team is what the user needs
- [ ] 2. Agree on the team name and owner email
- [ ] 3. Create the team
- [ ] 4. Sign in to activate ownership
- [ ] 5. Confirm and hand off
```

### 1. Check that a new hosted team is what the user needs

Unless the user has already answered, ask "Do you or your organization already have a hosted Patch team, or would you like to create one?" Wait for their answer. Continue to step 2 only if they explicitly choose to create a team.

| Situation | What to do instead |
| --- | --- |
| They run their own Patch server | No sign-up. The installer made them the first admin. Use `patch-react-native-setup` or `patch-capacitor-setup`. |
| They or their organization already have a hosted team | Skip sign-up. Follow the existing team instructions in step 2 of the app's setup skill to get the URLs from the dashboard. If they need access, an owner or admin can invite them with `cmpatch member invite`. |
| They are unsure whether a team exists | Pause sign-up. Have them check the dashboard or run `cmpatch team list --server-url https://ota.codemagicpatch.dev` after signing in (`cmpatch-capacitor` for Capacitor). If needed, ask them to check with their organization. |
| They want to add teammates to their team | `cmpatch member invite`, run by an owner or admin (step 5). |
| They are not sure they want Codemagic to host Patch | Explain the choice with [Pricing](https://patch.codemagic.io/docs/introduction/pricing.md) and let them decide. Hosted rates, including the free tier, are on the [Codemagic pricing page](https://codemagic.io/pricing/). Do not quote limits from memory. |

### 2. Agree on the team name and owner email

- **Team name**: 2 to 64 characters, no control characters. Runs of whitespace become one space. Names are unique across the hosted service, so a company or product name works better than a generic word. Ask the user; suggest the company or app name if they have no preference.
- **Owner email**: a verified email on the account they will sign in with. How providers match it:

| Provider | Email that matches the invitation |
| --- | --- |
| GitHub | Any verified address on the account. Sign-in also needs a verified primary address. |
| Bitbucket | The confirmed primary address only. |
| GitLab | The confirmed primary address, or a confirmed secondary when the primary is missing or unconfirmed. |

If the user signs in with GitHub and `gh` is signed in as that same account, `gh api user/emails --jq '.[] | select(.verified) | .email'` lists the verified addresses (it needs the `user:email` scope). Show them; let the user choose.

Repeat both values back to the user and wait for their go-ahead before step 3.

### 3. Create the team

Build the body with `jq` so names with quotes or non-ASCII characters stay valid JSON:

```bash
jq -n --arg team_name "<team name>" --arg owner_email "<email>" \
  '{team_name: $team_name, owner_email: $owner_email}' |
curl -sS -X POST https://onboarding.codemagicpatch.dev/v1/onboarding/teams \
  -H 'Content-Type: application/json' --data-binary @- \
  -w '\nHTTP %{http_code}\n'
```

Without `jq`, write the JSON yourself and escape `"` and `\` in the values. Send the request once and read the status.

**`201 Created`** returns:

| Field | Meaning |
| --- | --- |
| `team.id`, `team.name` | The new team. Keep the ID for `--team-id`. |
| `owner_email` | The email as the server stored it (lowercased). |
| `invitation.outcome` | `pending`: the user has no account on the hosted server yet; their first matching sign-in makes them owner. `accepted_existing_user` or `already_granted`: they already have an account and are owner now. |
| `invitation.expires_at` | When a `pending` invitation expires; `null` otherwise. |
| `sign_in_providers` | The providers the hosted server accepts, such as `github`. |
| `urls.api` | The API URL. Pass it as `--server-url` and put it in the app. |
| `urls.download_base` | The download base URL the app needs. Use it as given; do not derive it from the API URL. |
| `urls.team` | The team's page in the web dashboard. |

No email is sent. What you tell the user is the whole onboarding.

**Errors** come as `application/problem+json` with `detail`, `code` and sometimes `field`. Show `detail` to the user.

| Status and `code` | What to do |
| --- | --- |
| `400 validation-error` | Fix the field named in `field` with the user, then send again. Nothing was created. |
| `400 owner-invitation-refused` | Ownership could not be granted to that email. Check the address with the user. If it is right, they contact support. Nothing was created. |
| `409 team-conflict` | The name is taken. If the user signed up before, the team may be theirs: go to step 4 instead. Otherwise agree on another name. |
| `415` | The `Content-Type: application/json` header was missing. |
| `403` | The request did not go to `https://onboarding.codemagicpatch.dev/v1/onboarding/teams`, or it carried an `Origin` header. Use the exact URL and no extra headers. |
| `429` | Too many sign-up requests from this IP address. Tell the user and wait; the block can last up to an hour. Do not loop. |
| `500 onboarding-unconfirmed`, `503`, other `5xx`, or no response | The team may or may not exist. Do not retry. Tell the user to contact [Patch support](https://patch.codemagic.io/docs/introduction/support.md) with the team name and email. |

### 4. Sign in to activate ownership

Use the CLI that matches the user's app: `cmpatch` for React Native and Expo (`npm install -g @codemagic/patch-cli`), `cmpatch-capacitor` for Capacitor and Ionic (`npm install -g @codemagic/capacitor-patch-cli`). The two keep separate sign-ins.

```bash
cmpatch login --server-url <urls.api>
cmpatch-capacitor login --server-url <urls.api>   # Capacitor
```

Both take `--no-browser`, which prints the sign-in link instead of opening it. Use it when you run on a machine other than the one in front of the user, for example over SSH.

Start the command and tell the user:

- a browser page opens (or open the link it prints) on the hosted Patch dashboard;
- choose one of the providers from `sign_in_providers`;
- sign in with the account that has the owner email verified, and approve;
- tell you when the CLI reports it is signed in.

The dashboard at `urls.team` works the same way if the user prefers the browser.

- **`pending`**: the first sign-in with a matching account activates ownership. It must happen before `invitation.expires_at`.
- **`accepted_existing_user` / `already_granted`**: the user is already owner. They sign in as usual.
- **Sign-in refused (`registration_closed`)**: the account has no verified address that matches the invitation. Do not create another team: the name is taken by the one just made. Ask the user whether another of their accounts has that email verified. If none does, they contact support to have the invitation reissued.

### 5. Confirm and hand off

```bash
cmpatch whoami --server-url <urls.api>
cmpatch team list --server-url <urls.api>
```

(Use `cmpatch-capacitor` for Capacitor apps.) The new team should be listed with the user as owner.

- With one team, the CLI needs no team configuration. With several, pass `--team-id <team.id>` or set a default: `cmpatch config set team <team name>`.
- To invite teammates (only when the user asks): `cmpatch member invite --team-id <team.id> --email <email> --role developer`. This needs a browser sign-in, not a token. Teammates then sign in the same way as in step 4, with that email verified.

Report to the user:

- the team name and ID, and the owner email;
- whether ownership is active, or what is left (a `pending` invitation and its expiry);
- the API URL (`urls.api`) and the download base URL (`urls.download_base`);
- the next step.

To add Patch to an app, use `patch-react-native-setup` or `patch-capacitor-setup`. You have already completed step 2. Reuse the session, `urls.api` and `urls.download_base` in step 3.
