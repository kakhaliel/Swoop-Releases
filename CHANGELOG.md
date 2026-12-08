# What's new in Swoop

## v0.6.3 — 2026-12-08

- Maintenance release: no changes you'll notice.

## v0.6.2 — 2026-12-01

- Fixed: after the launch animation, the bar at the top of the window (title, buttons, search) showed in a brownish tint with a line under it. It's black like the rest of the window again.

## v0.6.1 — 2026-12-01

- Fixed: Swoop could keep saying it was up to date after a new version came out. Update checks now always ask GitHub directly. If your Swoop says it's up to date, download this version once by hand; later versions will arrive on their own.

## v0.6.0 — 2026-11-25

- New: a launch animation. When you open Swoop, a pixel arrow drops into the tray and the gull rises out of it, then the window appears. It takes about a second, a click skips it, and it doesn't play when Swoop opens for a link or at login, or right after an update. Turn it off in Settings → Appearance → Animation at launch.

## v0.5.0 — 2026-11-25

- New: playlists. Give Swoop a YouTube playlist (a course, an album, a series) and it lists every video with a check box. Pick the ones you want, Video or MP3, and they download in order as "01 - Title", "02 - Title"… in a folder named after the playlist.
- New: a link to one video inside a playlist offers the whole playlist, or Just This Video.

## v0.4.2 — 2026-11-25

- Fixed: when Swoop found an update while you were in another app, its window stayed hidden. Now the window stays up, a notification says the update is ready, and the Dock icon bounces.

## v0.4.1 — 2026-11-25

- Fixed: Swoop → Check for Updates… opened the About page instead of checking. Automatic checks and Check Now in Settings were not affected.

## v0.4.0 — 2026-11-25

- New: speed limit for all downloads together, videos included. Set it in Settings → Schedule, or pick one fast from the menu bar (Limit Speed: 0.5 to 20 MB/s).
- New: schedule. Start downloading at a set time each day (for example 2 AM), and pause everything at another (for example 8 AM).
- New: when all downloads finish, Swoop can put the Mac to sleep, shut it down, or quit itself, after a 30-second notice you can cancel.
- New: the Mac doesn't go to sleep on its own while something is downloading (the screen still can).

## v0.3.0 — 2026-11-25

- New: Swoop updates itself. It checks for a new version at launch and every few hours, shows what's new, and installs it with one click (Install and Restart). Running downloads are paused and pick up again after the restart. You can also check from Swoop → Check for Updates…, the menu bar, or Settings → General.
- New: after an update that brings a new browser extension, Swoop reminds you to click Reload and opens Chrome's extensions page for you.
- Note: from 0.2.2 or older, download this version by hand once. Every update after it arrives by itself.

## v0.2.2 — 2026-11-25

- Fixed: Instagram reels and posts download whole, with picture and sound and the post's own title. Before, a piece of another reel could be saved instead.
- Improved: videos that come as VP9, AV1 or MKV (Instagram, some YouTube qualities) are converted to H.264 MP4 after downloading, so QuickTime and every Mac app play them. You can turn this off in Settings → Video.
- Improved: portrait videos (reels, shorts) get the quality you picked. A 1080×1920 reel counts as 1080p instead of dropping to 540p.
- Improved: when a site is slow or the connection drops, Swoop tries again by itself (up to 3 times) before giving up.
- Note: after updating, click Reload on the Swoop extension in chrome://extensions.

## v0.2.1 — 2026-11-24

- Improved: videos on sites with their own embedded players now download. The extension picks up the video the browser is actually playing and sends it to Swoop, named after the page. Play the video for a second before you click Download.
- Improved: when a video turns out to be a plain file, Swoop downloads it on many connections, like any other file.
- Fixed: embedded players that answered "HTTP Error 404" now download, because Swoop asks for them as if coming from their own site.
- Note: after updating, click Reload on the Swoop extension in chrome://extensions (it needs one new permission).

## v0.2.0 — 2026-11-24

- New: download videos from YouTube, Vimeo, X, Instagram, TikTok and most video sites. Pick the quality, or MP3 to keep only the sound, for each download.
- New: a Download button appears over any video you point at in Chrome, Edge, Brave or Arc.
- New: Swoop's own window for each download from the browser: rename it, see its size, pick the folder, then Download, Later or Cancel. Chrome's "Save As" window no longer shows up first.
- New: files still downloading get Swoop's icon and a progress bar in Finder.
- New: Clear Finished (⌘⇧K) removes every finished download from the list at once. The files stay.
- Improved: the strip above the list matches the list's black.
- Improved: video titles show up in about a second.
- Fixed: YouTube links from a signed-in browser failed with "Requested format is not available".

## v0.1.0 — 2026-11-24

First release.

- New: downloads split across many connections, with more added automatically while it helps (up to 32).
- New: pause and resume, also after quitting Swoop; a file that changed on the server starts over.
- New: browser extension for Chrome, Edge, Brave and Arc that sends your downloads to Swoop, plus "Download with Swoop" on any link.
- New: menu bar icon with the total speed, a menu of running downloads and "Download Copied Link".
- New: queue, types, search and a notification when a download finishes.
- New: Pixel and Classic styles, and any accent color.
