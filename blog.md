---
layout: page
title: Blog
slug: /blog
---

<ul class="blog-list">
  {%- for post in site.posts %}
  <li>
    <span class="blog-date">{{ post.date | date: "%Y-%m-%d" }}</span>
    <a class="blog-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
  {%- endfor %}
</ul>
