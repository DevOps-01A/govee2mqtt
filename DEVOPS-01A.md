# DevOps-01A copy of govee2mqtt

A fork of [wez/govee2mqtt](https://github.com/wez/govee2mqtt), used as a Home
Assistant add-on until upstream releases a fix for Govee's 8 December 2026
change.

## Why

On 8 Dec 2026 Govee's Platform API started returning `"msg": null` (and no
`code`) when listing scenes for group devices such as DreamView, `GeneralGroup`
and `SameModeGroup`. govee2mqtt 2026.03.25 can't parse that, and the error
stops it registering every device with Home Assistant, so all Govee entities
go unavailable at the next Home Assistant restart (and a fresh start of the
bridge fails). Upstream reports: wez/govee2mqtt#760 and #763.

Since 10 Dec 2026 it also carries the fix for Govee's newer account sign-in.
Upstream still signs in with Govee's retired v1 login, which now answers
status 454, and without that sign-in the bridge gets no live (push) updates:
changes made in the Govee app or by voice reach Home Assistant only at the
next 15-minute poll. Upstream reports: wez/govee2mqtt#682, fix PR #652.

## What's different from upstream

- **The fix:** the two commits of wez/govee2mqtt PR 761 (by dchadd427), applied
  unchanged on top of upstream `main` (6f5a8449):
  - `msg` and `code` are optional in the scene-list response and in embedded
    request status;
  - a device whose scenes can't be fetched is logged and skipped instead of
    stopping registration;
  - tests for the replies Govee now sends.
- **The sign-in fix:** wez/govee2mqtt PR 652 (by florianhorner), applied
  unchanged: Govee's v2 login, the newer app version, and the emailed
  verification code (`govee_2fa_code` setting, `GOVEE_2FA_CODE`). On top of
  it (our commit):
  - if Govee refuses a sign-in that carried the code, the bridge tries once
    more without it, so a code left in the settings (expired by then) doesn't
    break later sign-ins;
  - asking Govee to email a code happens only at startup, at most once every
    5 minutes;
  - if the Govee account can't be used at startup, the bridge carries on
    with polling instead of stopping (upstream stops, and Home Assistant's
    watchdog then restarts it every few seconds, signing in each time, which
    can get the account locked for 24 hours);
  - after Govee refuses a sign-in, the bridge stops re-signing in until it's
    restarted.
- **The add-on** (`addon/`): its own name and slug (`govee2mqtt_devops01a`)
  so it installs next to the official one, amd64 only, and no prebuilt image:
  Home Assistant builds it from `addon/Dockerfile`, which downloads this
  repository's release and checks its SHA-256.
- **Workflows:** upstream's (which publish to wez's registry) are removed;
  `.github/workflows/devops-01a-release.yml` runs the tests and builds the
  release when a `v*` tag is pushed, and `devops-01a-check.yml` checks
  formatting, tests and lints on every push.

## Signing in with an emailed code

1. Put the Govee account email and password in the add-on settings, leave
   `govee_2fa_code` blank, and restart the add-on.
2. If Govee wants a code, the log says so and Govee emails a 4-digit code to
   the account's address.
3. Enter it in `govee_2fa_code` and restart within about 15 minutes. The log
   then shows `Connected to IoT`. The code should only be needed once: Govee
   remembers this bridge (its client ID comes from the email address).

## Making a release

1. Set `version` in `addon/config.yaml`, then tag the commit `v<version>` and push the tag.
2. When the workflow has finished, copy the SHA-256 from the release into
   `GOVEE_SHA256` in `addon/Dockerfile`, and commit.
3. In Home Assistant, check for updates in the add-on store and update the add-on.

## When to stop using it

When upstream releases a version with both fixes (watch wez/govee2mqtt#760
and #682), switch back: stop this add-on and set it not to start on boot, start the
official one and set it to start on boot, then uninstall this one. Both use
the same MQTT topics and entity IDs, so only one may run at a time.
