---
layout: page
title: Blog
permalink: /blog/
---

# Categorie
<ul>
  {%- for category in site.categories -%}
    <li>
      <a href="/blog/{{ category.name }}">{{ category[0] }}</a>
    </li>
  {%- endfor -%}
</ul>
<br>

# Articoli
<ul>
  {%- for post in site.posts -%}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
  {%- endfor -%}
</ul>
<br>
