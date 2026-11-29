+++
title = "Links"
layout = "sections"

# The page is built from the sections below, top to bottom. Each [[params.sections]] is one
# section: its type, its heading (leave it out for plain text) and what it shows.
# Types: text, links, webrings, tags, stats, copyright.
# A links section lists its buttons under each other; inline = true puts them side by side.

[[params.sections]]
  type = "text"
  text = """
They call the internet a web and it is. So these links are like silk threads to other places on the _information highway_. Wait—I thought it was a web, now it's a road network? In any case, these off-ramps will lead you to other locations online. Why am I explaining links to you anyway? You've probably known what links are for years at this point. 
"""

[[params.sections]]
  type = "links"
  heading = "Git"
  inline = true
  links = [
    { name = "GitHub", url = "https://github.com/jorisvandijk/" },
    { name = "GitLab", url = "https://gitlab.com/jorisvandijk/" },
    { name = "Codeberg", url = "https://codeberg.org/jorisvandijk/" },
  ]

# Each webring: its name, its home page, then the previous and next site, and a random site
# if the ring has one.
[[params.sections]]
  type = "webrings"
  heading = "Webrings"
  webrings = [
        {
      name = "Geek Ring",
      url = "https://geekring.net/",
      prev = "https://geekring.net/site/610/previous",
      next = "https://geekring.net/site/610/next",
      random = "https://geekring.net/site/610/random"
    },
        {
      name = "Hotline",
      url = "https://hotlinewebring.club/",
      prev = "https://hotlinewebring.club/joris/previous",
      next = "https://hotlinewebring.club/joris/next"
    },
    {
      name = "IndieWeb",
      url = "https://xn--sr8hvo.ws/",
      prev = "https://xn--sr8hvo.ws/previous",
      next = "https://xn--sr8hvo.ws/next",
      random = "https://xn--sr8hvo.ws/random"
    },
    {
      name = "No AI",
      url = "https://baccyflap.com/noai",
      prev = "https://baccyflap.com/noai/?prv&s=jvd",
      next = "https://baccyflap.com/noai/?nxt&s=jvd",
      random = "https://baccyflap.com/noai/?rnd"
    },
  ]

  [[params.sections]]
  type = "links"
  heading = "Indieweb"
  inline = true
  links = [
    { name = "mtwb.blog", url = "https://mtwb.blog" },
    { name = "onio.club", url = "https://onio.club/" },
  ]
+++
