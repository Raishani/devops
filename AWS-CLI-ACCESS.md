# AWS CLI access through Okta (no access keys)

Use the AWS CLI with the same Okta sign-in and MFA you use for the AWS console. No IAM access keys are created or stored. Credentials last one hour and are renewed by signing in again.

This guide covers the Workbench development account:

| | Account | Role | CLI profile |
|---|---|---|---|
| Hub (you sign in here through Okta) | `genpact-security` (446525311620) | `aimaestro-dev-appteam-role` | `genpact-hub` |
| Target (where you work) | `gch-us-dev-aimaestro` (297586728943) | `aimaestro-dev-appteam-role` | `aimaestro-dev` |

The CLI follows the same path as the console: Okta signs you into the hub role, and the `aimaestro-dev` profile switches into the target account automatically.

## Before you start

**Okta access.** Click the AWS tile on your Genpact Okta dashboard. If the "Select a role" page lists `aimaestro-dev-appteam-role` under `genpact-security`, you have access. If it doesn't, request it through the usual Okta or cloud-team process; the CLI cannot grant it.

**On your Mac:**

- [Homebrew](https://brew.sh)
- AWS CLI v2: `brew install awscli`
- Node.js 18 or newer: `brew install node`
- Google Chrome, in `/Applications`

The setup is for macOS only.

## Set up (once)

Download [setup-aws-cli.sh](../scripts/setup-aws-cli.sh) and run it:

```
chmod +x setup-aws-cli.sh
./setup-aws-cli.sh --dry-run    # optional: shows what it would change
./setup-aws-cli.sh
```

The script:

1. Installs `saml2aws`, the tool that signs in through Okta.
2. Builds the browser driver that `saml2aws` needs, from the official `playwright-core` npm package, and verifies the npm checksum. The driver download built into `saml2aws` no longer works (the old download host returns 404).
3. Configures `saml2aws` to sign in through the Okta AWS app in a Chrome window. TLS verification stays on, and no password is stored.
4. Adds the `aimaestro-dev` profile to `~/.aws/config`. Your other profiles are not touched.

It is safe to run again; anything already set up is left as it is.

If your hub role has a different name, pass it with `--role`, for example `./setup-aws-cli.sh --role aim-poc-appteam-role`. Run `./setup-aws-cli.sh --help` for all options.

## Sign in and use it

```
saml2aws login -a genpact-hub
```

A Chrome window opens on the Genpact Okta page. Sign in as usual with your password and Okta Verify. When Okta hands you to AWS, the window closes and the credentials are saved.

Check that it worked:

```
aws sts get-caller-identity --profile aimaestro-dev
```

The output should show account `297586728943` and a role ARN ending in `aimaestro-dev-appteam-role/...`.

Then add `--profile aimaestro-dev` to any AWS command, or set it for the whole terminal session:

```
export AWS_PROFILE=aimaestro-dev
aws s3 ls
```

Credentials expire after one hour. Run `saml2aws login -a genpact-hub` again when a command reports `ExpiredToken`.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Error authenticating to IdP ... /api/v1/authn ... 401` | `saml2aws` is in its Okta password mode, which Genpact Okta does not allow. Re-run the setup script; it configures the browser mode. |
| `could not install driver ... 404` from `playwright...azureedge.net` | The built-in driver download is gone. Re-run the setup script, which builds the driver locally. Don't pass `--download-browser-driver`. |
| `ExpiredToken` or "security token included in the request is expired" | The one-hour session ended. Run `saml2aws login -a genpact-hub`. |
| `AccessDenied` on `--profile aimaestro-dev`, but `--profile genpact-hub` works | The role you switch into in 297586728943 has a different name. Check it in the console after switching roles, then fix `role_arn` under `[profile aimaestro-dev]` in `~/.aws/config`. |
| The Okta AWS tile doesn't list the role | You don't have the Okta assignment yet; request access. |
| Chrome not found | Install Google Chrome in `/Applications`, or edit `CHROME=` at the top of the script. |

## Security notes

- No long-lived AWS keys: every credential comes from an Okta sign-in with MFA and expires after an hour.
- Your Okta password is never stored, and TLS certificate checks stay on.
- Don't share the contents of `~/.aws/credentials`; they are your personal session.
