---
layout: default
title: Sriracha driven development
description: Full-stack and platform engineering notes — Ruby, Go, Python, BigQuery.
---

{% for post in paginator.posts %}
<article class="post">
  <header class="post-header">
    <h2 class="post-title"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <p class="post-date">{{ post.date | date: "%B %d, %Y" }}</p>
  </header>
  <div class="post-content">
    {{ post.excerpt }}
  </div>
</article>
{% endfor %}

<nav class="pagination">
  {% if paginator.previous_page %}
    <a href="{{ paginator.previous_page_path | relative_url }}" class="previous">Newer</a>
  {% endif %}
  <span class="page-number">{{ paginator.page }} / {{ paginator.total_pages }}</span>
  {% if paginator.next_page %}
    <a href="{{ paginator.next_page_path | relative_url }}" class="next">Older</a>
  {% endif %}
</nav>

<p><a href="{{ '/posts/' | relative_url }}">Browse all posts →</a></p>
