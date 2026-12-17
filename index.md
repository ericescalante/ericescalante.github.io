---
layout: default
title: Sriracha driven development
description: Full-stack and platform engineering notes — Ruby, Go, Python, BigQuery.
---

<section class="about-me">
  <div style="float:left; margin:0 20px 10px 0;">
    <img src="{{ '/images/profile.jpeg' | relative_url }}" alt="Eric Escalante" width="160" />
  </div>
  <h2>About me</h2>
  <p>Full-stack and platform engineer. I'm a <strong>Certified Professional Google Cloud Architect</strong>, currently building data and platform infrastructure at Songkick, with previous stints at busuu, Factory Media and PRISA. When I'm not wrangling Go, Ruby, Python and BigQuery, you'll usually find me hunting down the spiciest thing on the menu.</p>
  <p><a href="{{ '/about/' | relative_url }}">More about me →</a></p>
  <p><a href="{{ '/docs/Eric-Escalante-CV-2026.pdf' | relative_url }}">Download my CV →</a></p>
  <div style="clear:both;"></div>
</section>

<hr />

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

{% if paginator.total_pages > 1 %}
<nav class="pagination">
  {% if paginator.previous_page %}
    <a href="{{ paginator.previous_page_path | relative_url }}" class="previous">Newer</a>
  {% endif %}
  <span class="page-number">{{ paginator.page }} / {{ paginator.total_pages }}</span>
  {% if paginator.next_page %}
    <a href="{{ paginator.next_page_path | relative_url }}" class="next">Older</a>
  {% endif %}
</nav>
{% endif %}

<p><a href="{{ '/posts/' | relative_url }}">Browse all posts →</a></p>
