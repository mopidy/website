+++
title = "mopidy-mowecl"

[extra]
type = "web"
images = ["/media/ext/mowecl.png"]

[extra.dev]
github = "sapristi/mopidy-mowecl"

[extra.dev.github_actions]
workflow = "test.yaml"

[extra.dist]
pypi = "mopidy-mowecl"

[extra.compat.mopidy4]
status = "unsupported"
note = "Mopidy 4 does not load this extension."
checked = 2026-09-16
+++

Clean and ergonomic web client for Mopidy. The library, playlists, etc are accessible from a single tree view.
Not suitable for small screens.
