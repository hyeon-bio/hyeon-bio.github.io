---
layout: page
permalink: /literature/
title: Literature
description: Comparative paper analyses and critical literature reviews.
nav: false
---

<div class="post">
  <ul class="post-list">
  {% assign posts = site.categories.literature %}
  {% if posts.size > 0 %}
    {% for post in posts %}
      <li>
        <h3><a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
        <p>{{ post.description }}</p>
        <p class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</p>
      </li>
    {% endfor %}
  {% else %}
    <p>Literature notes coming soon.</p>
  {% endif %}
  </ul>
</div>
