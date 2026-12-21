# Blueshift FAQ

[← Back to the README](../README.md)

**Does Blueshift deploy blueprints?**
No. Migrating creates the blueprint and stops there; deploying is done in Jamf
Pro, where it is recorded against your change process. Blueshift has no Deploy
button and doesn't ask for **Blueprints — Deploy**.

**Will it delete my configuration profiles?**
Not unless you ask. The recommended cleanup renames the original, unscopes it
and files it in the **Migrated by Blueshift** category, so it reaches no device
but can be restored by re-scoping. Deleting is offered last, as a red final step
you confirm by typing DELETE, and needs **Configuration profiles — Delete**.

**I migrated the wrong thing. Can I undo it?**
Yes, straight away: the result sheet has **Undo this migration**, which removes
the blueprint just created. The profile is untouched either way. Undo needs the
optional **Blueprints — Delete** permission on the integration; without it, the
undo fails with a 403 error.

**Does it need a Jamf Pro API client or password?**
No. One Jamf Account integration reaches both the Jamf Platform API and your Jamf
Pro tenant through the Jamf API gateway. See
[How Blueshift works](HOW-IT-WORKS.md#one-integration-through-the-jamf-api-gateway).

**What's the difference between Convert and Keep as Installed?**
Convert builds a new blueprint beside the profile, so devices install something
new and both manage the settings until you retire the original. Keep as Installed
lets the blueprint take over the installed profile with no reinstall, but nothing
becomes declarative. See
[Keeping a profile as installed](HOW-IT-WORKS.md#keeping-a-profile-as-installed).

**Jamf Pro logged a failed Remove Configuration Profile. Did something break?**
Not if you've just retired a profile kept as installed. The device has adopted it,
so it refuses MDM's command and keeps the settings.

**Can I undeploy a blueprint that kept a profile as installed?**
Be careful. With the original retired, undeploying removes the profile and its
settings from devices. With the original still scoped, Jamf Pro reinstalls it at
the next inventory update, and the settings are missing until then.

**Does Keep as Installed work on iPhone?**
It worked on a supervised iPhone on iOS 26.6 and 27.2. iPad and Apple TV haven't been
tested, so start with a test group.

**What does Blueshift send, and where?**
Every request goes to the Jamf API gateway for your region
(`{us|eu|apac}.api.jamfcloud.com`). When an editor needs the schema for a
declarative type, Blueshift also reads Apple's public `device-management`
repository on GitHub; that request carries nothing about your tenant.
Credentials stay in your login keychain and logs stay on the Mac.

**Why does the window open with data before it has connected?**
Blueshift keeps a copy of the profiles and blueprints it last read and opens on
it while it reconnects. Nothing can be changed until the connection is live. The
copy is readable only by your account; because profile payloads can contain
secrets such as Wi-Fi passwords, you can turn it off under **Settings ▸ Jamf ▸
Open on the last saved data**, which also deletes it.

**What happens to a payload type Blueshift doesn't recognise?**
It is wrapped and delivered as managed preferences, so its settings are kept.
Only types the API explicitly refuses are left out, and each is named first.

**Why must every blueprint have a device group?**
The Platform API refuses to create or save a blueprint without one. To keep one
unscoped, remove its groups in Jamf Pro afterwards.

**How is scope carried over?**
Create Blueprint fills in the matching device groups, and turns excluded devices
and groups into rules in the blueprint's activation condition. If something can't
be carried, Create waits until you build one smart group or accept the gap. See
[Scope](HOW-IT-WORKS.md#scope-comparison-smart-groups-and-all-scopes).

**Is building a smart group safe?**
It is created only when you click **Create Smart Group**, and nothing is
deployed. Before that, Blueshift shows every criterion, what is approximate or
impossible, and how deeply the group would nest. Jamf recommends nesting smart
groups only when necessary.

**Can Blueshift edit any blueprint?**
It edits only the values Jamf Pro's editor cannot open, on any blueprint;
everything else has **Edit in Jamf Pro**. It also edits scope and condition on
blueprints it migrated.

**Can I still edit a migrated blueprint in Jamf Pro?**
Usually. Profiles marked **Blueshift-editable** are the exception: they deploy
normally, but Jamf Pro's blueprint editor cannot open their values. Use **Edit
Values** (**Edit in Blueshift** on a blueprint), or the API.

**Can several admins use it on the same tenant?**
Yes. Share the record through a shared ledger folder or a `.blueshift` file, or
turn on **Let other admins see what's been migrated** in **Settings ▸ Migration
Record**, which tags each new blueprint's description. The tag is off by default.

**I use more than one Jamf tenant. Does history get mixed up?**
No. Migration history is kept separately for each Jamf environment.

**Does it handle iPhone and iPad profiles?**
Yes, through the same registry and converters as macOS profiles.

**Can I migrate a `.mobileconfig` from another MDM?**
Yes. Drag it in. A signed profile is read from inside its signature, and the
signer is shown; the blueprint itself isn't signed. Imported files sit in their
own section and come off the list with ⌫ or **Remove from List**.

**Can I rehearse a migration without changing anything?**
Yes: turn on **Dry Run**. Migrate, batch and retire all run, nothing is written
to Jamf, and the Jamf API still checks each blueprint. **Review Changes** lists
what would happen as migration steps, ready to paste into a change request.

**Do my Privacy Preferences still work on macOS 27?**
Yes. On macOS 27.3 they still grant the permission, locked, with a notification.
Apple's new App Settings privacy setting only asks the user, once, the first time
the app opens on a supervised Mac. **Create Blueprint** can add it beside Privacy
Preferences, for macOS 27 or later. Keep Privacy Preferences in place.

**Why is a payload with `$COMPUTERNAME` blocked?**
Blueprints don't substitute Jamf Pro variables: the device receives the literal
text. Blueshift names each variable and key, and the rest of the profile still
migrates.

**Can I try it without a tenant?**
Yes: `open -n /Applications/Blueshift.app --args -BlueshiftDemo YES` opens a
fictional tenant and never contacts Jamf.

**What does it run on?**
macOS 14 or newer.

**Is there a Windows version?**
No. See [Windows users](WINDOWS.md) for jamf-cli.

**Is it a supported Jamf product?**
No. Blueshift is a Jamf Concepts app, offered under the [Jamf Concepts Use Agreement](../LICENCE.md). Report problems in
[GitHub Issues](https://github.com/Jamf-Concepts/blueshift/issues).
