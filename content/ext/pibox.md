+++
title = "mopidy-pibox"

[extra]
type = "web"
logo = "/media/ext/pibox-logo.png"
images = ["/media/ext/pibox.png"]

[extra.dev]
github = "gbannerman/mopidy-pibox"
github_actions = true

[extra.dist]
pypi = "mopidy-pibox"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-pibox"

[extra.compat.mopidy4]
status = "supported"
since = "4.0.0"
checked = 2026-09-16
+++

A web client that allows multiple users to search for and queue songs as a group, via a clean and simple interface. Great for parties!

- Search for and queue songs using any Mopidy backend
- Vote to skip queued tracks
- Plays from a predefined playlist if no tracks are queued
- Prevents tracks from being queued again after they have been played or skipped
- Admins controls to pause/resume playback or skip current track
- Display view for showing on a TV or monitor
- Can be used offline without an internet connection using mopidy-local
