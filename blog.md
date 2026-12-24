---
layout: default
title: Blog
permalink: /blog/
---

<h1 class="page-title">Blog</h1>

<ul class="post-list">
  {% for post in site.posts %}
  <li>
    <a class="post-link" href="{{ post.url | relative_url }}">
      <span class="post-link-title">{{ post.title }}</span>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %d, %Y" }}</time>
    </a>
    {% if post.description %}
      <p class="post-desc">{{ post.description }}</p>
    {% else %}
      <p class="post-desc">{{ post.excerpt | strip_html | truncate: 200 }}</p>
    {% endif %}
  </li>
  {% endfor %}
</ul>
