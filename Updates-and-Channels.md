# Updates and Channels

Stockbar updates itself with [Sparkle](https://sparkle-project.org). It looks for a new version about once a day. When there is one, it shows the version and its release notes. Choose **Install Update** and Stockbar downloads it, checks it, installs it and reopens.

Everything runs on GitHub: Actions builds the app, Releases hosts the downloads, and the list of available updates is a signed file in the repository. There is no Apple developer account and no account of yours involved.

## Where to find the controls

**Settings → General → Updates** has:

| Control | What it does |
|---|---|
| **Version** | The version you are running. |
| **Update Channel** | **Stable**, **Testing** or **Experimental** (below). |
| **Check Automatically** | Turn off to check only when you ask. |
| **Check Now** | Checks immediately. The same as **Check for Updates…** in the **Stockbar** menu. It shows when it last checked. |

With automatic checks on, changing the channel checks again straight away. A change of channel takes effect once that channel has a build newer than the one you are running.

## The three channels

| Channel | What you get | Who it is for |
|---|---|---|
| **Stable** (default) | Released versions only. | Everyone. |
| **Testing** | Released versions, plus a build of every change as it lands in the `testing` branch, before it is released. May be rough. | People who want changes early and can tolerate a rough edge. |
| **Experimental** | Builds of the `experimental` branch: major changes or temporary tests that have not reached Testing yet. Things may break. A released version or a Testing build reaches it once the experimental branch includes it. New to the Stable channel in 3.8.0. | People helping to test a major change. |

**Experimental can go quiet for long periods.** The `experimental` branch is used only for major changes, such as an overhaul of the app, or for temporary testing. When nothing is being tested there, the channel offers nothing new. See [Branches and Releases](Branches-and-Releases).

Experimental builds are listed in a feed of their own, so they never appear on Stable or Testing. The two feeds are never mixed.

### Changing channel

**Stockbar never moves to an older build.**

- After switching back to **Stable**, you keep the testing or experimental build you have until a newer *released* version appears.
- After switching from **Experimental** to **Testing**, you keep your build until there is a Testing build newer than the one yours was built on.
- Going to a channel with newer builds updates you at the next check.

## How updates are verified

- **Downloads come from GitHub.** They are built by GitHub Actions from Stockbar's source and attached to its GitHub releases.
- **Every update is signed.** Stockbar installs an update only if it is signed with the update key whose public half is built into the app. A download or an update list that does not match is refused. The signature is checked before the download is unpacked, and an unsigned or altered update list is treated as untrusted.
- **The update list is signed too.** It lives on a branch only the release workflow writes to. Editing it by hand would break it for everyone.
- **Nothing about you is sent.** An update check fetches one file from GitHub. It sends nothing about you or your Mac beyond what any web request shows (your IP address and the Stockbar version), and no system profile.
- **Moving the app matters.** Stockbar must be in Applications to update itself. An app opened straight from Downloads runs from a read-only copy and cannot install an update.

How builds are made and numbered is on [Branches and Releases](Branches-and-Releases).

## Keychain prompt after an update

After each update, macOS asks once for access to your saved credentials. **Choose Always Allow.**

- Stockbar keeps every credential (the Trading 212 credentials, the Folync token and server, and the FMP and Twelve Data API keys) in **one** Keychain item, labelled "Stockbar credentials", so macOS asks once, not once per credential.
- Stockbar is built without an Apple developer account, so every build has a new signature, and macOS only remembers a Keychain answer for apps signed with an Apple-issued certificate. A self-signed certificate does not help.
- The first update to a version that keeps credentials in one item asks once more for each credential saved by the version before, to move it across. 3.7.0 introduced the single item.
- Until you answer, [Folync](Folync) shows **Waiting for Keychain access**, exchange rates do not refresh and Allocation has no sector data. Everything recovers within a minute of **Always Allow**.
- Going back to a version earlier than 3.7.0 means entering the Folync token, Trading 212 credentials and API keys again, because earlier versions do not read the new item.

## The first launch of a download

A downloaded copy needs **Open Anyway** once per Mac ([Installation](Installation#open-anyway-in-privacy--security)). Updates installed by Stockbar itself are not blocked.

## Development builds

A build made from source in Xcode (or with `script/develop.sh run`) shows only its version in Settings, with a note. The updater is off in Debug builds and in test or acceptance runs.

## When an update will not install

- Move Stockbar to **Applications** and reopen it.
- Check that you are online and that the channel you chose has a newer build.
- See [Troubleshooting](Troubleshooting#an-update-will-not-install).
