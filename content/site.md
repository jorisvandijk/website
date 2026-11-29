---
title: "This Website"
aliases:
  - /site/
date: 2026-11-29
draft: false
---
## The base
This website is built on [Hugo](https://gohugo.io). Hosted on [GitHub](https://github.com) and served through [Cloudflare](https://www.cloudflare.com/). It uses a custom theme named _Levee_, which is my first ever from-scratch Hugo theme. In the previous iteration of the site I edited the PaperMod theme to fit my style. This time 'round it's custom all the way, baby!

## The name
Like I said, the theme's called _Levee_.

> A levee (/ˈlɛvi/ or /ˈlɛveɪ/), is an elevated ridge alongside the banks of a river, often intended to protect against flooding of the area adjoining the river. Alternatively, it is called a dike (American English), dyke (Commonwealth English), floodbank, or stop bank.

— [Wikipedia](https://en.wikipedia.org/wiki/Levee)

Basically it's a different word for a dyke, which would be translated to _dijk_ in Dutch. My last name is _van Dijk_.

> Van Dijk (Dutch pronunciation: [vɑn ˈdɛik]) is a Dutch toponymic surname meaning "from (the) dike". With 56,441 people, it was the fifth most common name in the Netherlands in 2007.

— [Wikipedia](https://en.wikipedia.org/wiki/Van_Dijk)

Something regarding the nineties would have made more sense, but I was already building the theme before the idea of the 90's look ever came in. I named it after myself because this is the first time I made a theme for Hugo. I think it looks nice too, _Levee_. It's a word that's not used very ofter either. Unless you're—I dunno—a levee inspector. Then I think you'd use the word all the time. So much so, it will have lost all meaning... so let's have it mean my theme instead.

## The look
As touched on before, the theme's heavily inspired by the nineties—the best era there ever was. This is seen in the bold and bright colors, the weird shapes, and the squiggles found on the background of the content pane. The sugarcane striping on the menu pane—not so much. I just like the look and it give a different visual effect. It is not supposed to be a one-to-one copy of something made in that era, but more of a modern-day reinterpretation. A tribute.

I also wanted a change from the drab, dark, flat and simple looks I've [used in the past](/posts/this-domain/). The last few iterations of this place also used a pre-made color theme called [Everforest](https://github.com/sainnhe/everforest) and slight derivations there on. I like these colors as they're pastel and warm, but I've tired of looking at them. Time for something more bold!

## The colors
Ah yes. The colors. It's hard to name the set of colors used. _90s arcade_ and a _Saved By The Bell-look_ come to mind. They're bold, bright neon colors and they're harder or bolder on this site than they'd have been in the 90s. I think it gives it a more modern look and it is more punchy. For people that like to know this sort of thing, these are the main colors used:

- {{< swatch pink >}} `#ff5fa2` pink _(neon sunset)_
- {{< swatch yellow >}} `#ffd23f` yellow _(lamplight)_
- {{< swatch cyan >}} `#3ddbd9` cyan _(fresh turquoise)_
- {{< swatch orange >}} `#ff8c42` orange _(orange bell pepper)_
- {{< swatch green >}} `#66da4e` green _(fresh green)_
{.plain}

The color names are according to [colornamer.robertcooper.me](https://colornamer.robertcooper.me/), which is just silly fun.

## The fonts
You need to be able to read the text and since making everything _Comic Sans_ is a crime against humanity, I'm using the following fonts:

- {{< font display "https://fonts.google.com/specimen/Bebas+Neue" >}} for the all-caps text in buttons and the logo.
- {{< font body "https://fonts.google.com/specimen/Space+Grotesk" >}} as the main body's font.
- {{< font code "https://fonts.google.com/specimen/Fira+Code" >}} to display code in codeblocks.
{.plain}

All three licensed under the [SIL Open Font License Version 1.1 ](https://openfontlicense.org/open-font-license-official-text/).

## The scripts
Unfortunately this website uses JavaScript, because some things cannot be done with HTML and CSS only. Currently the site uses it for:

1. **Theme switching**. To toggle between light and dark themes on the fly, without changing global preferences.
2. **Permalink for Microblog**. In order for a permalink to make you land on the right paginated page, where the post is on.
3. **Copy button**. Codeblocks have a copy button to copy the code.
4. **TOC highlighting**. Denoting which heading you're on in the Table Of Content.
5. **TOC autoscroll**. Scrolling the menu to follow the TOC.
6. **Back to top**. The one in the menu, not the one on the bottom of the content.
7. **More button**. The "More" sign in the menu, which scrolls the menu to the end when clicked.
8. **Random quotes**. This is currently NOT in use. I am debating if I want this, but if I do, it will pick a quote at random and place it under the logo, instead of the hero text except on the index page.

None of these things are required and the site works fine without them. It's just a little more pizazz and some quality of life things.