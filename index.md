---
layout: post-index
title: Sriracha driven development
description: Full-stack and platform engineering notes — Ruby, Go, Python, BigQuery.
tags: [ruby, golang, python, bigquery, google-cloud]
comments: false
image:
  feature: background.jpg
  credit: 
  creditlink: 
---

<section class="about-me">
  <div style="float:left; margin:0 20px 10px 0;">
    <img src="{{ site.url }}/images/profile.jpeg" alt="Eric Escalante" width="160" />
  </div>
  <h2>About me</h2>
  <p>Full-stack and platform engineer. I'm a <strong>Certified Professional Google Cloud Architect</strong>, currently building data and platform infrastructure at Songkick, with previous stints at busuu, Factory Media and PRISA. When I'm not wrangling Go, Ruby, Python and BigQuery, you'll usually find me hunting down the spiciest thing on the menu — I genuinely enjoy spicy food (the sriracha in the tagline is no joke).</p>
  <p><a href="{{ site.url }}/about/">More about me →</a></p>
  <div style="clear:both;"></div>
</section>

<hr />

{% for post in paginator.posts %}
<article class="hentry">
  <header>
    {% if post.image.feature %}
      <div class="entry-image-index">
        <a href="{{ site.url }}{{ post.url }}" title="{{ post.title }}"><img src="{{ site.url }}/images/{{ post.image.feature }}" alt="{{ post.title }}"></a>
      </div><!-- /.entry-image -->
    {% endif %}
    <div class="entry-meta">
      <span class="entry-date date published updated"><time datetime="{{ post.date | date_to_xmlschema }}"><a href="{{ site.url }}{{ post.url }}">{{ post.date | date: "%B %d, %Y" }}</a></time></span><span class="author vcard"><span class="fn"><a href="{{ site.url }}/about/" title="About {{ site.owner.name }}">{{ site.owner.name }}</a></span></span>
      {% if site.reading_time %}
      <span class="entry-reading-time">
        <i class="fa fa-clock-o"></i>
        {% include read-time-index.html %}
      </span><!-- /.entry-reading-time -->
      {% endif %}
    </div><!-- /.entry-meta -->
    {% if post.link %}
      <h1 class="entry-title"><a href="{{ site.url }}{{ post.url }}" class="permalink" rel="bookmark" title="{{ post.title }}"><i class="fa fa-bookmark"></i></a> <a href="{{ post.link }}">{{ post.title }}</a></h1>
    {% else %}
      <h1 class="entry-title"><a href="{{ site.url }}{{ post.url }}" rel="bookmark" title="{{ post.title }}" itemprop="url">{{ post.title }}</a></h1>
    {% endif %}
  </header>
  <div class="entry-content">
    {{ post.content }}
  </div><!-- /.entry-content -->
</article><!-- /.hentry -->
{% endfor %}

{% include pagination.html %}