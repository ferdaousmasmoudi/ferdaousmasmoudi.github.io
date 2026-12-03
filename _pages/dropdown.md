---
layout: page
card_listing: true
title: submenus
nav: false
nav_order: 8
dropdown: false
children:
  - title: bookshelf
    permalink: /books/
  - title: divider
  - title: blog
    permalink: /blog/
---

<nav class="directory-links" aria-label="{{ page.title }}">
  {% for child in page.children %}
    {% unless child.title == 'divider' %}
      <a class="reading-panel" href="{{ child.permalink | relative_url }}">{{ child.title }}</a>
    {% endunless %}
  {% endfor %}
</nav>
