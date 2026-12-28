+++
title = "mopidy-muse"

[extra]
logo = "/media/ext/muse-logo.png"
type = "web"
images = ["/media/ext/muse.jpg"]

[extra.dev]
github = "cristianpb/muse"

[extra.dist]
pypi = "mopidy-muse"

[extra.compat.mopidy4]
status = "unknown"
note = "Mopidy 4 starts with this extension if you install `setuptools<81` too. The web client did not show the current track in our test."
checked = 2026-12-28
+++

A light web client with support for Snapcast volume control, track search and
playlists edition. Built with Svelte and Sapper.

For more information see [this post](https://cristianpb.github.io/blog/mopidy-muse).
