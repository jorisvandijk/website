+++
title = "Colophon"
layout = "sections"
aliases = ["/feeds/"]

# The page is built from the sections below, top to bottom. Each [[params.sections]] is one
# section: its type, its heading (leave it out for plain text) and what it shows.
# Types: text, links, webrings, tags, stats, copyright.
# A links section lists its buttons under each other; inline = true puts them side by side.

[[params.sections]]
  type = "text"
  text = """
This homepage was made with [Hugo](https://gohugo.io) and uses a custom theme called _Levee_, which is a play on my last name. It is heavily inspired by the nineties—the best era there ever was.

![88x31](/img/jorisvandijk_com-88x31.gif)
"""
  button = { name = "About site", url = "/site/" }

[[params.sections]]
  type = "tags"
  heading = "Tags"

[[params.sections]]
  type = "links"
  heading = "Feeds"
  inline = true
  links = [
    { name = "Blog", url = "/posts/index.xml" },
    { name = "Microblog", url = "/microblog/index.xml" },
  ]

[[params.sections]]
  type = "stats"
  heading = "Stats"

# {year} becomes the year the site is built. The site feed uses this notice too.
[[params.sections]]
  type = "copyright"
  heading = "License"
  text = """
Copyright © {year} [Joris van Dijk](/joris). Except where otherwise noted, text and images on this site are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Code (code blocks, scripts, snippets) under the [MIT License](https://opensource.org/license/mit).
"""

[[params.sections]]
  type = "copyright"
  heading = "Disclaimer"
  text = """
The content on this website is provided for educational and entertainment purposes only. Everything here reflects my own experiences, opinions and experiments, and is shared in good faith. That doesn't make it suitable for your particular situation.

Anything you do based on the content of this website is entirely at your own risk. I accept no liability for damages, loss, injury, data loss, broken hardware, misconfigured systems, burnt houses, or other unfortunate consequences resulting from following anything published here. If you break it, that's on you.

By accessing and using this website, you acknowledge and accept these terms. If you don't agree, you're free to close this tab and surf elsewhere.
"""
+++
