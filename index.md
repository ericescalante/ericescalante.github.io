---
layout: default
title: <span style="color: var(--sriracha-red);">Sriracha</span> driven development
description: Full-stack and platform engineering notes — Ruby, Go, Python, BigQuery.
---

<section class="about-me">
  <div class="about-content">
    <img src="{{ '/images/profile.jpeg' | relative_url }}" alt="Eric Escalante" width="160" height="160" />
    <div class="about-text">
      <h2>About me</h2>
      <p>Full-stack and platform engineer. I'm a <strong>Certified Professional Google Cloud Architect</strong>, currently building data and platform infrastructure at Songkick, with previous stints at busuu, Factory Media and PRISA. When I'm not wrangling Go, Ruby, Python and BigQuery, you'll usually find me hunting down the spiciest thing on the menu.</p>
      <div class="cta-buttons">
        <a href="{{ '/docs/Eric-Escalante-CV-2026.pdf' | relative_url }}" class="btn btn-primary">Download my CV</a>
        <a href="{{ '/posts/' | relative_url }}" class="btn btn-secondary">Browse all posts</a>
      </div>
    </div>
  </div>
</section>

{% if paginator.posts.size > 0 %}
<section class="recent-posts">
  <h2>Recent Posts</h2>
  
  {% for post in paginator.posts %}
    <article class="post-card">
      <header class="post-header">
        <h3 class="post-title">
          <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
        </h3>
        
        <div class="post-meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">
            {{ post.date | date: "%B %d, %Y" }}
          </time>
          
          {% assign words = post.content | number_of_words %}
          {% assign reading_time = words | divided_by: 200 %}
          {% if reading_time > 0 %}
            <span class="reading-time">
              {{ reading_time }} minute{% if reading_time != 1 %}s{% endif %} read
            </span>
          {% endif %}
        </div>
      </header>
      
      <div class="post-content">
        {{ post.excerpt }}
      </div>
      
      {% if post.tags.size > 0 %}
        <footer class="post-footer">
          <div class="post-tags">
            {% for tag in post.tags %}
              <a href="{{ '/tags/#' | append: tag | relative_url }}" class="tag" rel="tag">{{ tag }}</a>{% unless forloop.last %}, {% endunless %}
            {% endfor %}
          </div>
        </footer>
      {% endif %}
    </article>
  {% endfor %}
</section>
{% endif %}

{% if paginator.total_pages > 1 %}
<nav class="pagination" aria-label="Pagination">
  {% if paginator.previous_page %}
    <a href="{{ paginator.previous_page_path | relative_url }}" class="pagination-link" rel="prev">
      ← Newer posts
    </a>
  {% endif %}
  
  <span class="page-number">Page {{ paginator.page }} of {{ paginator.total_pages }}</span>
  
  {% if paginator.next_page %}
    <a href="{{ paginator.next_page_path | relative_url }}" class="pagination-link" rel="next">
      Older posts →
    </a>
  {% endif %}
</nav>
{% endif %}

<style>
.about-me {
  background-color: var(--bg-secondary);
  border-radius: 8px;
  padding: 2.5rem;
  margin-bottom: 3rem;
}

.about-content {
  display: flex;
  gap: 2rem;
  align-items: flex-start;
}

.about-content img {
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  flex-shrink: 0;
}

.about-text {
  flex: 1;
}

.about-text h2 {
  margin-top: 0;
  margin-bottom: 1rem;
}

.about-text p {
  margin-bottom: 1.5rem;
  line-height: 1.7;
}

.cta-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  border-radius: 6px;
  font-weight: 500;
  text-decoration: none;
  transition: all 0.2s ease;
}

.btn-primary {
  background-color: var(--accent-primary);
  color: white;
}

.btn-primary:hover {
  background-color: var(--accent-hover);
  color: white;
  text-decoration: none;
  transform: translateY(-2px);
}

.btn-secondary {
  background-color: var(--bg-tertiary);
  color: var(--text-primary);
}

.btn-secondary:hover {
  background-color: var(--border-color);
  color: var(--text-primary);
  text-decoration: none;
  transform: translateY(-2px);
}

.recent-posts {
  margin-bottom: 3rem;
}

.recent-posts h2 {
  margin-bottom: 2rem;
  padding-bottom: 0.75rem;
  border-bottom: 2px solid var(--accent-primary);
}

.post-card {
  padding: 2rem;
  margin-bottom: 2rem;
  background-color: var(--bg-secondary);
  border-radius: 8px;
  transition: all 0.2s ease;
}

.post-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.post-header {
  margin-bottom: 1rem;
}

.post-title {
  font-size: 1.5rem;
  margin-bottom: 0.75rem;
}

.post-title a {
  color: var(--text-primary);
}

.post-title a:hover {
  color: var(--accent-primary);
}

.post-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  align-items: center;
  color: var(--text-muted);
  font-size: 0.9rem;
}

.post-meta .reading-time::before {
  content: "•";
  margin-right: 0.75rem;
}

.post-content {
  color: var(--text-secondary);
  line-height: 1.7;
  margin-bottom: 1rem;
}

.post-footer {
  padding-top: 1rem;
  border-top: 1px solid var(--border-color);
}

.post-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.post-tags .tag {
  background-color: var(--bg-tertiary);
  color: var(--text-primary);
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
  font-size: 0.85rem;
  text-decoration: none;
  transition: all 0.2s ease;
}

.post-tags .tag:hover {
  background-color: var(--accent-primary);
  color: white;
  text-decoration: none;
}

.pagination {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  margin-top: 3rem;
  padding-top: 2rem;
  border-top: 1px solid var(--border-color);
}

.pagination-link {
  padding: 0.75rem 1.5rem;
  background-color: var(--bg-secondary);
  border-radius: 6px;
  font-weight: 500;
  transition: all 0.2s ease;
}

.pagination-link:hover {
  background-color: var(--accent-primary);
  color: white;
  text-decoration: none;
}

.page-number {
  color: var(--text-muted);
  font-weight: 500;
}

@media (max-width: 768px) {
  .about-content {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
  
  .cta-buttons {
    justify-content: center;
  }
  
  .pagination {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>

