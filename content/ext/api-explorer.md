+++
title = "mopidy-api-explorer"

[extra]
type = "web"
images = ["/media/ext/api-explorer.jpg"]

[extra.dev]
github = "mopidy/mopidy-api-explorer"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-api-explorer"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-api-explorer"

[extra.compat.mopidy4]
status = "supported"
since = "2.0.0"
checked = 2026-09-16
+++

A web client that lets you explore Mopidy's JSON-RPC API, including the
available methods, their parameters, and the data they return. Useful when
developing Mopidy clients or extensions.
