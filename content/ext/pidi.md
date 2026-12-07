+++
title = "mopidy-pidi"

[extra]
type = "frontend"

[extra.dev]
github = "pimoroni/mopidy-pidi"
circleci = true
codecov = true

[extra.dist]
pypi = "mopidy-pidi"

[extra.compat.mopidy4]
status = "unknown"
note = "Not tested."
checked = 2026-09-16
+++

Frontend for displaying track info and album art using PiDi display plugins.

PiDi display plugins includes support for the 240x240 pixels ST7789 display,
which is sold both as
[a standalone display](https://www.adafruit.com/product/3787) and
as part Pimoroni's
[Pirate Audio](https://shop.pimoroni.com/collections/pirate-audio) DACs.
