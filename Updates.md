> [Home](Home) · ReRiff additions

# Automatic client updates

Setup includes a link to the GitHub repository.

Click **Update from GitHub** while the game is closed. The launcher downloads
the latest stable release for your platform, verifies its SHA256 and package
contents, applies the update with backups and rollback, then reopens itself.
The title bar shows the running version. Settings and saved data are retained.

In the beta channel (**1.5.0-beta.10** and later) this button is the popout
**Updates…** window: it shows the installed version, a Stable / Beta channel
selector, a read-only release-notes preview, and **Check now**, **Install
`<version>`** and **Close** controls. Opening the launcher normally does not
check for updates.

Stable is the default channel. Check **Experimental releases (prereleases)**
to test betas, or uncheck it to return to stable. New betas use `X.X.X-beta.N`,
with older `X.X.X-N` names retained for updater compatibility.

Experimental updates select the most recently published GitHub prerelease;
stable updates use GitHub Latest. The updater verifies the selected release's
package and skips an already installed version unless you switch channels or
request a test reinstall.

If an older launcher cannot recognize beta names or download current installers,
install the current release manually once. Your settings and saved data are
preserved.
Client updates do not update the Docker server.

## Repeat-start performance and diagnostics

Version 1.4.x caches successful automatic no-update checks for 15 minutes; manual
**Update from GitHub** still checks GitHub. Unchanged audio hashes are cached for
repeat registration, and archive operations stream data to reduce memory use.
These changes do not guarantee a particular startup time or frame rate.

Diagnostics include timestamps and available installation/account/server IDs.
Review logs before sharing and keep INI credentials private. Local changes that
are not a release show **development build** in the launcher and game.
