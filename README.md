# Elet Media · YouTube TV pilot

ID7 builds for invited testers. See the [latest beta](https://github.com/elet-ai-lab/elet-media-beta/releases/latest) for changes. The regular release remains on the [main page](https://github.com/elet-ai-lab/elet-media). This repository is public. Do not post personal details, account links, QR codes or network profiles here.

## Update an existing beta

While parked in P, refresh the existing beta source in MGU Store. Open **Elet Media → Update**. Keep the app installed and use the same source. If no update appears, check the installed version and wait for the catalog to refresh.

## Connect MGU Store for the first time

The beta requires MGU Store with mgu-deploy 0.8.34 or later and mgu-updater 0.8.65 or later. These two Store tools are separate from the 10 catalog components. Update Store first if either is missing or outdated.

1. In P, wait for current downloads to finish. Open **Sources → Add source → GitHub** and enter `elet-ai-lab/elet-media-beta`. Choose **Releases**.
2. Wait for 10 components. If the catalog fails to load, leave the original source in place and stop here.
3. Save the original source address. If that source still owns Elet Media, remove only its source entry. Keep the application installed. Select **Update** on the Elet Media card.
4. If the update fails, wait for Store to finish, check the installed version and restore the original source if needed. Returning to the original source does not downgrade the app. Use **Undo update** only if Store offers it. Recovery was tested on a simulated profile. Vehicle testing is pending.

## Before testing

Use only while parked in P. If a normal vehicle function is affected, stop testing. Select the profile yourself on first use. Saving the profile choice is optional. The beta uses the Elet Media YouTube audio service 0.1.2 for the TV player. It runs locally and starts automatically. Removing a Store source does not uninstall the service. Store can undo an update when it has kept the earlier version. Removing the source cannot revert an installed copy.

Automatic tester reports are off by default. Allowing them sends only new warning and error codes, counts, source category and app version until exit. The service receives the network address. Accepted summaries are kept up to 30 days. Turning reports off cancels pending delivery. Participation is optional.

[Privacy](https://github.com/elet-ai-lab/elet-media/blob/main/PRIVACY.md) · [Credits and terms](https://github.com/elet-ai-lab/elet-media/blob/main/NOTICE.md) · [Unchanged playback component sources from 0.4.103](https://github.com/elet-ai-lab/elet-media/tree/v0.4.103/video-service)

Elet Media is supplied for pilot testing. This is a package distribution, with no general open-source license for the entire application. Third-party terms are preserved in package/javascript/licenses. The audio service archive includes its MIT license and source. MGU Store reads this catalog over HTTPS and verifies package lengths and SHA-256. It is separate from signed in-app updates.
