# Blueshift

> **New in 1.8.1:** steadier on large fleets (no crash, 100,000 devices in
> seconds, accurate rollout status); migrated settings open in Jamf Pro's own
> editor; signed profiles migrate; payloads that wouldn't work are blocked up
> front with the reason; retire warns and lets you decide; and Dry Run reads as
> the migration it rehearses. See [What's new](#whats-new).

> **This repository contains no source code.** It hosts documentation, release
> builds and the issue tracker for Blueshift. Compiled builds are published
> under [Releases](https://github.com/Jamf-Concepts/blueshift/releases).

Move Jamf Pro configuration profiles to Jamf Blueprints — and see exactly what
will happen *before* anything is sent.

Blueshift is a macOS app for Jamf admins. It reads your configuration profiles,
gives every payload a verdict, creates the blueprint through the Jamf Platform
API with the profile's scope carried across, and then helps you retire the
original so two things never manage the same settings.

> **A Jamf Concepts app** — that is what the yellow CONCEPTS ribbon on its icon
> means. Blueshift is not a supported Jamf product. It creates blueprints but
> never deploys them — deployment stays in Jamf Pro.

| | |
|---|---|
| ![Overview](docs/screenshots/overview.png) **Overview** — where the migration stands, and the next step. | ![Profiles](docs/screenshots/profiles.png) **Profiles** — every profile, its scope, and what each payload becomes. |
| ![Create Blueprint](docs/screenshots/migrate-scope.png) **Create Blueprint** — the scope compared line by line, with a recommendation. | ![Smart group](docs/screenshots/migrate-smartgroup.png) **Build a smart group** — one group that says what the whole scope said. |
| ![Blueprints](docs/screenshots/blueprints.png) **Blueprints** — scope, contents and per-device rollout. | ![Migrations](docs/screenshots/migrations.png) **Migrations** — what moved, and what is left to retire. |
| ![Keep as Installed](docs/screenshots/migrate-keep.png) **Keep as Installed** — devices keep the profile, and the blueprint takes it over. | ![Retire a kept profile](docs/screenshots/retire-kept.png) **Retire** — what to expect before an adopted profile's original goes. |
| ![Migration Evidence](docs/screenshots/evidence.png) **Migration Evidence** — every device that had the profile, checked against the blueprint. | ![Devices](docs/screenshots/profile-devices.png) **Before migrating** — who has the profile, and who its scope reaches. |
| ![Dry Run](docs/screenshots/dry-run.png) **Dry Run** — what the run would do, as migration steps, with Jamf's verdict. Nothing is sent. | ![Export several](docs/screenshots/blueprints-export.png) **Export several** — one report or one Terraform file for the blueprints you select. |

More screenshots: [Devices](docs/screenshots/devices.png) ·
[Activity](docs/screenshots/activity.png) ·
[Payload Registry](docs/screenshots/registry.png) ·
[Help](docs/screenshots/help.png) ·
[Settings](docs/screenshots/settings-jamf.png) ·
[Migration Record](docs/screenshots/settings-record.png)

## What it does

- **Preview before sending.** Every payload gets a verdict — native declarative,
  supported, wrapped as managed preferences, or blocked — before anything
  reaches the API, so a blueprint never fails with an unexplained
  `VALIDATION_FAILURE`.
- **Migrate one or many.** macOS, iOS and iPadOS profiles, from Jamf Pro or a
  `.mobileconfig` on disk. Passcode, Safari, software-update and Rapid Security
  Response settings become native declarative components.
- **Keep a profile as installed.** Instead of converting it, let the blueprint
  take the profile over where it is, with no reinstall and no gap on devices. See
  [Keeping a profile as installed](docs/HOW-IT-WORKS.md#keeping-a-profile-as-installed).
- **Carry the scope across.** Every target, limitation and exclusion is compared
  with what a blueprint can express, and Blueshift can build one smart group
  that covers the rest.
- **Prove it, device by device.** Before migrating, Blueshift records which
  devices have the profile. Afterwards, **Check Blueprint** checks each one
  against the blueprint by serial number: verified, pending, failed, or **not
  covered** (had the profile, but the blueprint doesn't reach it). Export the
  evidence as PDF, Excel or CSV.
- **Rehearse with Dry Run.** Do everything against production with nothing
  changed, retire included. Blueprint creates are still validated by the Jamf
  API without being created, and **Review Changes** lists what would happen as
  migration steps: create the blueprint, rename, unscope, file under a category.
- **Hand it to Terraform.** Export any blueprint, a batch, or every migration as
  a resource for Jamf's Terraform provider (`jamf/jamfplatform`), or as the raw
  API request, instead of letting Blueshift create it. Existing blueprints come
  with an `import` block.
- **Export reports.** Pre-migration and migration evidence for a profile, a
  report for any set of blueprints you select, or the whole fleet, as PDF,
  Excel or CSV.
- **Stay ahead of an expiring secret.** Record when the API client's secret
  expires; the Overview reminds you beforehand, and an expired secret is named
  as such instead of a generic sign-in failure.
- **Retire the original.** Rename and unscope it (the default) or delete it, so
  the old profile stops managing the same settings. Before unscoping or deleting
  it, Blueshift checks the rollout and every device that had the profile. If any
  isn't confirmed, it names them and asks you to confirm; deleting also needs
  DELETE typed.
- **Work as a team.** Every blueprint records who migrated it and which profile
  it replaced, so every admin sees the same picture.

## Install

1. Download `Blueshift-<version>.dmg` from
   [Releases](https://github.com/Jamf-Concepts/blueshift/releases).
2. Open it and drag **Blueshift** to **Applications**. Requires **macOS 14 or
   later**.

The app is signed by Jamf and notarised by Apple. Credentials are stored in your
login keychain; the first time you connect, macOS may ask twice to allow
Blueshift to use them — choose **Always Allow**.

## Get started

![Settings ▸ Jamf](docs/screenshots/connect.png)

Blueshift needs one **Jamf Account integration**. It reaches both the Jamf
Platform API and your Jamf Pro tenant through the Jamf API gateway — there is no
Jamf Pro API client or password to set up.

1. Sign in to **Jamf Account** (account.jamf.com). Your Jamf Pro tenant must be
   onboarded to the Jamf Platform.
2. Open **Integrations → Create integration**, set the level to **Platform
   environment**, and choose the environment your Jamf Pro is linked to.
3. Tick the permissions [below](#permissions) — at least the five marked
   **Required**.
4. Save, then copy the **client ID**, the **client secret** (shown once) and the
   **environment ID** (the environment pill under **Integration details**).
5. In Blueshift, open **Settings ▸ Jamf**, choose your region, paste the three
   values and click **Test Connection**. A wrong region is corrected
   automatically.

Then migrate:

1. **Profiles** — select a profile and review its verdicts and scope.
2. **Create Blueprint** — choose **Convert** or **Keep as Installed**; check the
   name, description and scope comparison; use the recommended groups or build a
   smart group; click **Create**.
3. **Migrations** — once the blueprint is proven, **Retire the original
   profile**.

Every screen is explained in the built-in Help (**Help ▸ Blueshift Help**, ⌘?).

## Permissions

Tick these on one integration in **Jamf Account → Integrations**, at the
**Platform environment** level. The table is grouped the way Jamf Account's
integration editor shows them. The same table is in **Settings ▸ Jamf ▸ Required
access**, where clicking a tick shows why it's needed.

**Required**: Blueshift can't migrate without it. **Retire**: needed to retire
the original profile. **Optional**: switches on one feature; without it, everything
else keeps working.

| Section | Permission | Create | Read | Update | Delete |
|---|---|:-:|:-:|:-:|:-:|
| Inventory | Devices | | Optional | | |
| | Device groups | Optional | **Required** | | |
| Deployment | Blueprints | **Required** | **Required** | **Required** | Optional |
| | Configuration profiles | | **Required** | Retire | Optional |
| | Declarations reporting | | Optional | | |
| Infrastructure | Jamf Pro server URL | | Optional | | |
| | Activation code | | Optional | | |
| Organizational context | Categories | Retire | Retire | | |
| | Buildings | | Optional | | |
| | Departments | | Optional | | |

<details>
<summary>What each permission is for, and the request that needs it</summary>

| Permission | Needed for | Endpoint |
|---|---|---|
| Configuration profiles — Read | **Required.** Lists your Mac and mobile profiles and reads their payloads | `GET proclassic/osxconfigurationprofiles`, `…/mobiledeviceconfigurationprofiles` |
| Blueprints — Read | **Required.** Lists blueprints, their scope, components and settings, and the components this tenant offers | `GET blueprints/v1/blueprints`, `blueprints/v1/blueprint-components` |
| Blueprints — Create | **Required.** The migration itself | `POST blueprints/v1/blueprints` |
| Blueprints — Update | **Required.** Scope, activation condition and values after creation | `PATCH blueprints/v1/blueprints/{id}` |
| Device groups — Read | **Required.** The groups a blueprint is scoped to and what a profile's scope is matched against; Evidence also resolves a profile's groups to devices | `GET device-groups/v1/device-groups`, `proclassic/computergroups`, `proclassic/mobiledevicegroups` |
| Configuration profiles — Update | **Retire.** Renames, re-files and unscopes the original | `PUT proclassic/…configurationprofiles/id/{id}` |
| Categories — Read | **Retire.** Finds the **Migrated by Blueshift** category | `GET proclassic/categories` |
| Categories — Create | **Retire.** Creates that category the first time; not needed if you make it in Jamf Pro | `POST proclassic/categories/id/0` |
| Configuration profiles — Delete | Optional. Deleting an original outright | `DELETE proclassic/…configurationprofiles/id/{id}` |
| Blueprints — Delete | Optional. **Undo** straight after a migration | `DELETE blueprints/v1/blueprints/{id}` |
| Device groups — Create | Optional. **Build a smart group** | `POST device-groups/v1/device-groups` |
| Devices — Read | Optional. Device names in rollout reports; Migration Evidence for Macs and mobile devices; finds this Mac for "Migrated by" | `GET devices/v1/devices`, `pro/v4/computers-inventory`, `pro/v2/mobile-devices/detail` |
| Declarations reporting — Read | Optional. Per-device rollout status | `GET ddm/report/v1/devices/{id}/declarations` |
| Jamf Pro server URL — Read | Optional. **Open in Jamf Pro** links | `GET pro/v1/jamf-pro-server-url` |
| Activation code — Read | Optional. The organisation name beside the connection; the code itself is never stored | `GET proclassic/activationcode` |
| Buildings — Read | Optional. Evidence and smart groups by building | `GET pro/v1/buildings` |
| Departments — Read | Optional. The same for departments, and your department in blueprint descriptions | `GET pro/v1/departments` |

</details>

Blueshift never deploys a blueprint, so it doesn't need **Blueprints — Deploy**.
Migrating needs no Jamf Pro computer or mobile device group access: that's only
for Migration Evidence. Permission changes can take a minute or two to apply;
then choose **Reconnect**.

## Troubleshooting

| Symptom | What to do |
|---|---|
| `invalid_client` in every region | The client ID or secret is wrong, or a Jamf Pro API client was pasted in. Create the integration in Jamf Account at the **Platform environment** level. |
| `REQUEST_CONTEXT_NOT_PROVIDED` or an environment error | The environment ID is missing or wrong. Copy it from the environment pill under **Integration details**. |
| `403 BAD_PERMISSIONS` on one feature | The integration lacks that permission. Add it in Jamf Account, wait a minute or two, then **Reconnect**. |
| A blueprint fails with `VALIDATION_FAILURE` | Open **Payload Registry → Re-check against this tenant** and migrate again. If the API names a missing key, Blueshift offers to re-send that payload as managed preferences. |
| A profile shows as **Unreadable** | It is empty or not a property list. Signed profiles are read from 1.8.1 on; export it again from its source and drag it in. |
| Blueprint scope will not save | Every blueprint needs at least one device group — the Platform API refuses an empty scope. |
| Retire names devices and asks you to confirm | The blueprint isn't deployed yet, or some devices that had the profile are pending, failed or not covered. Deploy it and wait until they report, or confirm to go ahead anyway. |
| A failed **Remove Configuration Profile** after retiring a kept profile | The device keeps the profile and its settings. See [Known gaps](#known-gaps). |
| A failed **Install Configuration Profile** after renaming a kept profile | Expected. The device keeps the old name until the blueprint next updates the profile. |
| **Keep as Installed** is greyed out | The reason is listed under it. Use **Convert**. |

More answers: [FAQ](docs/FAQ.md).

## Logging

Blueshift writes to the macOS unified log under the subsystem
`com.blueshift.app`, with categories such as `connection`, `profiles`,
`blueprints`, `migration` and `network`. **Window ▸ Blueshift Log Console**
(⇧⌘L) shows it live inside the app, with filters and export. From a terminal:

```bash
log show --predicate 'subsystem == "com.blueshift.app"' --info --last 1h
log stream --predicate 'subsystem == "com.blueshift.app"' --level debug
```

In Console.app, search for `subsystem:com.blueshift.app`. Request logs record
method, path, status, timing and size — never bodies or credentials.

## Known gaps

- **Every blueprint needs at least one device group.** The Platform API refuses
  an empty scope, although Jamf Pro's own editor allows it.
- **Network segments, iBeacons and user groups** in a profile's scope cannot be
  expressed as blueprint scope or smart group criteria; Blueshift lists them so
  you can decide.
- **A blueprint with no components cannot be edited through the API.** Add its
  contents in Jamf Pro first.
- **Jamf Pro variables don't work in blueprints.** `$COMPUTERNAME`, `$USERNAME`,
  `$EMAIL` and the like reach the device as literal text, not the device's
  values, so a payload that uses one is blocked and stays in Jamf Pro. The rest
  of the profile still migrates.
- **Retire warns; it doesn't stop you.** If a device that had the profile is
  pending, failed or not covered by the blueprint, Blueshift names it and asks
  you to confirm. Going ahead removes the profile's settings from that device.
- **Coverage is checked against who had the profile when it was migrated.**
  A device that gets the profile later isn't in that list, and a migration from
  before 1.8 has no list, so only the blueprint's own rollout counts are checked.
- **Not every profile can be kept as installed.** A payload whose `PayloadUUID`
  differs from its `PayloadIdentifier`, or a type the API refuses, can't be
  adopted; Blueshift names the reason. Editing an adopted profile later changes
  its install date on devices, though it stays one profile.
- **Keep as Installed needs care.** Don't undeploy the blueprint after retiring
  the original: devices it no longer manages lose the settings. Jamf Pro
  can also keep sending devices a Remove command they refuse, so failed commands
  can pile up on a large fleet. Use **Convert** there, or start with a small group.
  It hasn't been tested on iPad or Apple TV. See
  [Keeping a profile as installed](docs/HOW-IT-WORKS.md#keeping-a-profile-as-installed).

## What's new

| Version | What's new |
|---|---|
| **1.8.1** | Large fleets: no crash, fast loading, accurate rollout status. Jamf Pro's own components, signed profiles, blocks for payloads that wouldn't work, retire that warns, a clearer Dry Run. [Full list](#changes-from-180-to-181). |
| 1.8.0 | Migration Evidence, Dry Run, reports in PDF, Excel and CSV, Terraform export, a secret expiry reminder, more profiles moved as Apple's declarations, and Check for Updates. |
| 1.7.14 | Built, signed and notarised by Jamf, with a disk image. |
| 1.7.13 | Keep as Installed: the blueprint takes over the profile already on each device. |
| 1.7.11 | Edit in Jamf Pro; a blueprint is never scoped more broadly than its profile. |
| 1.7.0 – 1.7.10 | Scope compared line by line, with a smart group built to match. |
| 1.6 | One credential, through the Jamf API gateway. |
| 1.3 – 1.5 | Readiness report, keyboard navigation, faster launch. |
| 1.1 – 1.2 | Batch migration; edit settings as plists. |
| 1.0 | First release. |

### Changes from 1.8.0 to 1.8.1

**In short:** 1.8.1 makes Blueshift dependable on large fleets, lands migrated
settings in Jamf Pro's own components, migrates signed profiles, blocks payloads
that would deploy but not work, and turns retire into a warning you can act on
instead of a refusal. It fixes two reported issues (#11, #12).

#### New

- **Jamf Pro's own components.** Keyboard, Siri, Apple Intelligence, DNS,
  account, SSO, IKEv2 VPN and other declarations become Jamf Pro components
  instead of Custom Declarations, so they open in Jamf Pro's editor.
  **Upgrade to declarative** is marked *Recommended*.
- **Switch older blueprints in place.** Blueprints migrated by earlier versions
  can move to those components, keeping each step's condition.
- **Signed profiles migrate.** Blueshift reads the profile inside its signature
  and shows the signer and whether it's trusted. (Blueprints aren't signed.)
- **Disk Management Policy.** Media mount controls become Jamf's Disk
  Management Policy (macOS 15).
- **Every deprecated Restrictions key moves.** Each Restrictions key Apple
  deprecated in favour of a declaration now moves across.
- **Blocked up front, with the reason.** Payloads using Jamf Pro variables
  (blueprints deliver them as literal text, so each variable is named),
  payloads pointing at a certificate the blueprint can't carry (the certificate
  is named), and payloads the Jamf API would reject.
- **Retire warns instead of refusing.** Blueshift checks the rollout and every
  device that had the profile, names any that aren't confirmed, and asks you to
  decide. Deleting needs DELETE typed. Retiring several at once uses the same
  sheet.
- **Dry Run, end to end.** Retire runs in Dry Run too, **Review Changes** lists
  what would happen as migration steps, and anything simulated is tagged
  *Dry Run*.
- **Imported files.** `.mobileconfig` files you drag in are counted on their own
  and can be removed from the list.
- **Blueprint components are tagged** *Migrated by Blueshift* or *Added in Jamf
  Pro*. The tag in a blueprint's description is now a setting, off by default.

#### Improved

- **100,000 devices load in about 8 seconds** instead of over two minutes, and
  the window stays responsive. The launch scan no longer reads every device, and
  the Devices list draws the first 2,000 matches with a prompt to search.
- **Requests stay within Jamf's rate limits** and retry when the API is busy.
  Blueprint reports for more than 300 devices come from one fleet-wide request.
- **Redesigned screens.** Overview, migration detail and Retire; required access
  as a Create/Read/Update/Delete table, with the reason for each permission.
- **Jamf Pro's words.** Blueprint status reads Deployed, Never deployed or Saved
  but not deployed, and payloads are declarative or legacy, as Jamf Pro says.
- Clicking a blueprint or device responds straight away, even during the launch
  scan.
- Apple's device-management schema is updated to the 27.3 beta.
- A new disk image window, and the Concepts ribbon moves clear of the Dock badge.

#### Fixed

- Large fleets no longer crash the blueprint scan when the API returns a device
  on two pages ([#12](https://github.com/Jamf-Concepts/blueshift/issues/12)).
- The blueprint list keeps loading past an entry it can't read
  ([#11](https://github.com/Jamf-Concepts/blueshift/issues/11)).
- Pending devices are counted as pending, not failed, and devices a blueprint's
  OS condition excludes show as *Not applicable*.
- Rollout reports keep sampling until a device reports, instead of showing
  nothing.
- Group membership is read fresh when devices are checked, and a group that
  can't be read in full isn't treated as complete.
- The profile list survives a failed reload instead of emptying.
- Moving declarations into Jamf's components never takes a blueprint past ten
  steps.
- Disk Management keeps *read-only after authentication* in the legacy payload,
  since the declaration can't express it.
- App Settings sends bundle IDs as strings, as Apple's schema has them.
- A migration whose blueprint was deleted gets its own stage, offers no Retire,
  and the profile can be migrated again.
- Dry Run migrations no longer offer Edit Values for a blueprint that was never
  created.
- Migration detail buttons wrap instead of being cut off.
- CSV exports neutralise cells that look like spreadsheet formulas, and the
  update check only opens GitHub pages over HTTPS.
- The disk image shows no scroll bar in Finder on macOS 26.

The full list is in each [release](https://github.com/Jamf-Concepts/blueshift/releases).

## More

- [How Blueshift works](docs/HOW-IT-WORKS.md) — verdicts, readiness, scope and
  smart groups, retiring originals, working as a team
- [FAQ](docs/FAQ.md)
- [Windows users](docs/WINDOWS.md) — the same migration with jamf-cli

## Dependencies and Software Bill of Materials

Blueshift uses Apple system frameworks (SwiftUI, AppKit, Foundation,
Security, OSLog, IOKit, CryptoKit) and one third-party package, pulled in via
Swift Package Manager:

| Package | Version | License | Home repository | License file |
| --- | --- | --- | --- | --- |
| TelemetryDeck SwiftSDK | 2.14.2 | MIT | [github](https://github.com/TelemetryDeck/SwiftSDK) | [LICENSE](https://github.com/TelemetryDeck/SwiftSDK/blob/main/LICENSE) |

See [Privacy](#privacy) for what it reports and how to turn it off.

## Network and data

Blueshift talks only to the Jamf API gateway for your region
(`{us|eu|apac}.api.jamfcloud.com`) and, for declarative schemas, Apple's public
`device-management` repository on GitHub, plus the one anonymous launch signal
described under [Privacy](#privacy). Credentials stay in your login keychain and
logs stay on the Mac.

## Privacy

We use TelemetryDeck to know how often the app is opened. That helps us decide
if we should keep working on the idea. The information is anonymous: nothing
about your tenant, profiles, blueprints or devices is sent.

To turn it off, open **Blueshift ▸ Settings ▸ Jamf** and enable **Opt out of
analytics**. It takes effect from the next launch.

See [Jamf's Privacy Policy](https://www.jamf.com/trust-center/privacy/privacy-policy/)
for information on data handling.

## Thank you

Thanks to Jordy Thery for [Profile2Blueprint](https://github.com/JordyThery/Profile2Blueprint) and his feedback, which shaped **Keep as Installed**.

## Where to get help

If you encounter a bug or have a feature request, please open an issue via
[GitHub Issues](https://github.com/Jamf-Concepts/blueshift/issues). Release notes
are in [GitHub Releases](https://github.com/Jamf-Concepts/blueshift/releases).
For more information about Jamf Concepts, please see the
[Jamf Concepts website](https://concepts.jamf.com).

## Terms of Use

This project is offered under the
[Jamf Concepts Use Agreement](https://resources.jamf.com/documents/jamf-concept-projects-use-agreement.pdf).
For information on how Jamf handles personal data, please see the
[Jamf Privacy Policy](https://jamf.com/privacy).

*Copyright 2026, Jamf Software LLC*
