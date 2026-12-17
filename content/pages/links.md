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
    {
      name = "Static Quest",
      url = "https://static.quest/",
      prev = "https://static.quest/previous?host=jorisvandijk.com",
      next = "https://static.quest/next?host=jorisvandijk.com",
      random = "https://static.quest/random",
    },
    {
      name = "Retronaut",
      url = "https://webring.dinhe.net/",
      prev = "https://webring.dinhe.net/prev/jorisvandijk.com/links",
      next = "https://webring.dinhe.net/next/jorisvandijk.com/links",
      random = "https://webring.dinhe.net/random",
    },
  ]

[[params.sections]]
  type = "text"
  heading = "88x31"
  text = """
Wanna trade buttons? Feel free to grab mine. Shoot me [a message](/joris/#contact) if you do, so I can add yours here too.
"""

  buttons = [
    { src = "/jorisvandijk-8831.gif", name = "Jorisvandijk.com", url = "https://jorisvandijk.com/" },
   ]

# Every image in static/8831 shows up as a button. Link one by adding it below.
[[params.sections]]
  type = "buttons"
  folder = "8831"
  buttons = [
    { file = "cobbland-8831.jpg", name = "cobb.land", url = "https://cobb.land/" },
    { file = "lmnt-animated.gif", name = "lmnt.me", url = "https://lmnt.me/" },
    { file = "dark-potion-button.webp", name = "darkpotionstudios.com", url = "https://darkpotionstudios.com" },
    { file = "rhyswynne.gif", name = "Rhys Wynne", url = "https://www.rhyswynne.co.uk/" },
    { file = "joelchronopfp.png", name = "joelchrono.xyz", url = "https://joelchrono.xyz/" },
    { file = "renkotsuban.webp", name = "Midnight Reading", url = "https://renkotsuban.com/" },
    { file = "pgbutton.gif", name = "Pink Gallica", url = "https://pinkgallica.com/" },
    { file = "oniobutton2.gif", name = "onio.club", url = "https://onio.club/" },
    { file = "robophobia_button.gif", name = "Robophobia", url = "https://robophobia.org/" },
    { file = "schafe-sind-bessere-rasenmaher.gif", name = "Schafe sind bessere Rasenmäher", url = "https://schafe-sind-bessere-rasenmaeher.de" },
    # { file = "", name = "", url = "" },
  ]
+++

