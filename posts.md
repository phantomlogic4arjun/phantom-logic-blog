---
layout: page
title: Posts
permalink: /posts/
---

A collection of experiments, ideas, and things I'm learning along the way.

<ul class="post-list">
{% for post in site.posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</span>
    <h3>
      <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    </h3>
  </li>
{% endfor %}
</ul>
