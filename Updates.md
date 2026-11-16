# Automatic client updates

Setup includes a link to the GitHub repository.

Click **Update from GitHub** while the game is closed. The launcher downloads
the latest stable release for your platform, verifies its SHA256 and package
contents, applies the update with backups and rollback, then reopens itself.
The title bar shows the running version. Settings and saved data are retained.

Stable is the default channel. Check **Use experimental releases (prereleases)**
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
