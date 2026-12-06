+++
title = "Applications"
aliases = ["/stack/"]
date = 2026-12-03
draft = false
layout = "sections"

[[params.sections]]
type = "text"
text = """
The following are the programs I use for basically all my computing. This list will probably \
change over time, but for now this is it. If I change this list, I'll add a note about the update \
to it.
"""

# One card per app; name is required. Optional per app: category (chip next to the name),
# description (the text box), flavour (italic line), license, cost, url (Project page tab),
# logo (file next to this page) and logoBy (logo credit, default the name).
[[params.sections]]
type = "apps"
heading = "macOS"
apps = [
  { name = "LibreWolf", category = "Browser", logo = "librewolf.svg", license = "MPL-2.0", cost = "Free", url = "https://librewolf.net", flavour = "A wolf that keeps quiet.", description = "uBlock Origin comes built in. Firefox with the telemetry taken out." },
  { name = "Kitty", category = "Terminal", logo = "kitty.svg", license = "GPL-3.0", cost = "Free", url = "https://sw.kovidgoyal.net/kitty/", flavour = "Fast, and it purrs.", description = "Smooth scrolling, even in huge logs. Small add-ons for diffs and images." },
  { name = "VSCodium", category = "IDE", logo = "vscodium.svg", license = "MIT", cost = "Free", url = "https://vscodium.com", flavour = "All the code, none of the snooping.", description = "The whole Open VSX shelf. VS Code, minus Microsoft's telemetry." },
  { name = "Bitwarden", category = "Password manager", logo = "bitwarden.svg", license = "GPL-3.0", cost = "Free", url = "https://bitwarden.com", flavour = "One vault to keep them all.", description = "Logins filled in on every device. Share a secret that deletes itself." },
  { name = "Discord", category = "Chat", license = "Closed", cost = "Free", url = "https://discord.com", flavour = "Where the group chat lives.", description = "Drop into a call with one click. Every community in one sidebar." },
  { name = "GIMP", category = "Graphics", license = "GPL-3.0", cost = "Free", url = "https://www.gimp.org", flavour = "Photoshop's free cousin.", description = "Stack, mask and blend away. A drawer full of effects." },
  { name = "Home Assistant", category = "Smart home", logo = "home-assistant.svg", license = "Apache-2.0", cost = "Free", url = "https://www.home-assistant.io", flavour = "The house runs itself.", description = "Lights follow the sun on their own. Every switch in the house, one screen." },
  { name = "Malum", category = "Window manager", flavour = "Order out of window chaos.", description = "Windows snap into place. Move it all without a mouse." },
  { name = "MarkEdit", category = "Markdown editor", license = "MIT", cost = "Free", url = "https://github.com/MarkEdit-app/MarkEdit", flavour = "Plain text, done right.", description = "Markdown, rendered as you type. Opens before you blink." },
  { name = "MPV", category = "Video player", logo = "mpv.svg", license = "GPL-2.0", cost = "Free", url = "https://mpv.io", flavour = "No buttons, all movie.", description = "Every format you throw at it. Bend it to your will with Lua." },
  { name = "Apple Notes", category = "Notes", logoBy = "Apple", license = "Closed", cost = "Free", flavour = "Where ideas land first.", description = "Same notes on Mac and iPhone. Jot from any corner of the screen." },
  { name = "Apple Mail", category = "Email", logoBy = "Apple", license = "Closed", cost = "Free", flavour = "You've got mail.", description = "Filters that sort as mail comes in. A fresh address for every signup." },
  { name = "NewsBoat", category = "RSS", license = "MIT", cost = "Free", url = "https://newsboat.org", flavour = "The news, minus the noise.", description = "Every site in one terminal list. Read, tag and open with a keystroke." },
]

[[params.sections]]
type = "text"
heading = "LibreWolf extensions"
text = """
- uBlock
- I still don't care about cookies
- NoScript
- SponsorBlock
"""

[[params.sections]]
type = "text"
heading = "iOS"
text = """
- Music: Amperfy
- Gallery: Immich
- Entertainment: Jellyfin
- Browser: Orion
"""

[[params.sections]]
type = "text"
heading = "TBD"
text = "This list is sad and will get improved upon."
+++
