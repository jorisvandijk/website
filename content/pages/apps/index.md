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

# One card per app. Optional per app: logo (file next to this page), logoBy (logo credit, default
# the name), url (Project page tag), license, cost, flavour and moves = [{ name, text }, ...].
[[params.sections]]
type = "apps"
heading = "macOS"
apps = [
  { name = "LibreWolf", category = "Browser", logo = "librewolf.svg", license = "MPL-2.0", cost = "Free", url = "https://librewolf.net", flavour = "A wolf that keeps quiet.", moves = [{ name = "Ad block", text = "uBlock Origin comes built in." }, { name = "Quiet mode", text = "Firefox with the telemetry taken out." }] },
  { name = "Kitty", category = "Terminal", logo = "kitty.svg", license = "GPL-3.0", cost = "Free", url = "https://sw.kovidgoyal.net/kitty/", flavour = "Fast, and it purrs.", moves = [{ name = "GPU draw", text = "Smooth scrolling, even in huge logs." }, { name = "Kittens", text = "Small add-ons for diffs and images." }] },
  { name = "VSCodium", category = "IDE", logo = "vscodium.svg", license = "MIT", cost = "Free", url = "https://vscodium.com", flavour = "All the code, none of the snooping.", moves = [{ name = "Extensions", text = "The whole Open VSX shelf." }, { name = "No tracking", text = "VS Code, minus Microsoft's telemetry." }] },
  { name = "Bitwarden", category = "Password manager", logo = "bitwarden.svg", license = "GPL-3.0", cost = "Free", url = "https://bitwarden.com", flavour = "One vault to keep them all.", moves = [{ name = "Autofill", text = "Logins filled in on every device." }, { name = "Send", text = "Share a secret that deletes itself." }] },
  { name = "Discord", category = "Chat", license = "Closed", cost = "Free", url = "https://discord.com", flavour = "Where the group chat lives.", moves = [{ name = "Voice", text = "Drop into a call with one click." }, { name = "Servers", text = "Every community in one sidebar." }] },
  { name = "GIMP", category = "Graphics", license = "GPL-3.0", cost = "Free", url = "https://www.gimp.org", flavour = "Photoshop's free cousin.", moves = [{ name = "Layers", text = "Stack, mask and blend away." }, { name = "Filters", text = "A drawer full of effects." }] },
  { name = "Home Assistant", category = "Smart home", logo = "home-assistant.svg", license = "Apache-2.0", cost = "Free", url = "https://www.home-assistant.io", flavour = "The house runs itself.", moves = [{ name = "Automate", text = "Lights follow the sun on their own." }, { name = "Dashboards", text = "Every switch in the house, one screen." }] },
  { name = "Malum", category = "Window manager", flavour = "Order out of window chaos.", moves = [{ name = "Tiling", text = "Windows snap into place." }, { name = "Hotkeys", text = "Move it all without a mouse." }] },
  { name = "MarkEdit", category = "Markdown editor", license = "MIT", cost = "Free", url = "https://github.com/MarkEdit-app/MarkEdit", flavour = "Plain text, done right.", moves = [{ name = "Live preview", text = "Markdown, rendered as you type." }, { name = "Lightweight", text = "Opens before you blink." }] },
  { name = "MPV", category = "Video player", logo = "mpv.svg", license = "GPL-2.0", cost = "Free", url = "https://mpv.io", flavour = "No buttons, all movie.", moves = [{ name = "Plays anything", text = "Every format you throw at it." }, { name = "Scripts", text = "Bend it to your will with Lua." }] },
  { name = "Apple Notes", category = "Notes", logoBy = "Apple", license = "Closed", cost = "Free", flavour = "Where ideas land first.", moves = [{ name = "Sync", text = "Same notes on Mac and iPhone." }, { name = "Quick note", text = "Jot from any corner of the screen." }] },
  { name = "Apple Mail", category = "Email", logoBy = "Apple", license = "Closed", cost = "Free", flavour = "You've got mail.", moves = [{ name = "Smart boxes", text = "Filters that sort as mail comes in." }, { name = "Hide my email", text = "A fresh address for every signup." }] },
  { name = "NewsBoat", category = "RSS", license = "MIT", cost = "Free", url = "https://newsboat.org", flavour = "The news, minus the noise.", moves = [{ name = "Feeds", text = "Every site in one terminal list." }, { name = "Macros", text = "Read, tag and open with a keystroke." }] },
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
