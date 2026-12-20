---
layout: default
title: Tags
description: Browse all posts by topic
permalink: /tags/
---

<div class="tags-page">
  <h1>{{ page.title }}</h1>
  
  {% assign tags = site.tags | sort %}
  {% if tags.size == 0 %}
    <p>No tags have been used yet.</p>
  {% else %}
    <div class="tag-cloud">
      {% for tag in tags %}
        {% assign tag_name = tag[0] %}
        {% assign tag_posts = tag[1] %}
        <button class="tag-button" data-tag="{{ tag_name | slugify }}" aria-pressed="false">
          {{ tag_name }} <span class="tag-count">({{ tag_posts.size }})</span>
        </button>
      {% endfor %}
    </div>

    <div class="tag-results">
      {% for tag in tags %}
        {% assign tag_name = tag[0] %}
        {% assign tag_posts = tag[1] | sort: 'date' | reverse %}
        <section class="tag-section" id="{{ tag_name | slugify }}" hidden>
          <h2>{{ tag_name }} <span class="tag-count">({{ tag_posts.size }})</span></h2>
          <ul class="post-list">
            {% for post in tag_posts %}
              <li>
                <article class="post-preview">
                  <h3>
                    <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
                  </h3>
                  <div class="post-meta">
                    <time datetime="{{ post.date | date_to_xmlschema }}">
                      {{ post.date | date: "%B %d, %Y" }}
                    </time>
                    {% assign words = post.content | number_of_words %}
                    {% assign reading_time = words | divided_by: 200 %}
                    {% if reading_time > 0 %}
                      <span class="reading-time">{{ reading_time }} minute{% if reading_time != 1 %}s{% endif %} read</span>
                    {% endif %}
                  </div>
                  {% if post.excerpt %}
                    <p class="post-excerpt">{{ post.excerpt | strip_html | truncate: 200 }}</p>
                  {% endif %}
                </article>
              </li>
            {% endfor %}
          </ul>
        </section>
      {% endfor %}
    </div>
  {% endif %}
</div>

<style>
.tags-page {
  max-width: 48rem;
  margin: 0 auto;
}

.tag-cloud {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 3rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid var(--border-color);
}

.tag-button {
  background-color: var(--bg-secondary);
  color: var(--text-primary);
  border: 1px solid var(--border-color);
  padding: 0.5rem 1rem;
  border-radius: 999px;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.2s ease;
  font-family: inherit;
}

.tag-button:hover {
  background-color: var(--bg-tertiary);
  transform: translateY(-1px);
}

.tag-button[aria-pressed="true"] {
  background-color: var(--accent-primary);
  color: white;
  border-color: var(--accent-primary);
}

.tag-button:focus-visible {
  outline: 2px solid var(--accent-primary);
  outline-offset: 2px;
}

.tag-count {
  opacity: 0.7;
  font-size: 0.85em;
}

.tag-section {
  margin-bottom: 3rem;
}

.tag-section h2 {
  margin-top: 0;
  margin-bottom: 1.5rem;
}

.post-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.post-preview {
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  background-color: var(--bg-secondary);
  border-radius: 6px;
  transition: all 0.2s ease;
}

.post-preview:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.post-preview h3 {
  margin-top: 0;
  margin-bottom: 0.75rem;
  font-size: 1.25rem;
}

.post-preview h3 a {
  color: var(--text-primary);
}

.post-preview h3 a:hover {
  color: var(--accent-primary);
}

.post-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  align-items: center;
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-bottom: 0.75rem;
}

.post-meta .reading-time::before {
  content: "•";
  margin-right: 0.75rem;
}

.post-excerpt {
  color: var(--text-secondary);
  line-height: 1.6;
  margin-bottom: 0;
}

@media (max-width: 768px) {
  .tag-cloud {
    gap: 0.5rem;
  }
  
  .tag-button {
    font-size: 0.9rem;
    padding: 0.4rem 0.85rem;
  }
}
</style>

<script>
// Tag filtering functionality
(function() {
  'use strict';
  
  const tagButtons = document.querySelectorAll('.tag-button');
  const tagSections = document.querySelectorAll('.tag-section');
  
  function showTag(tagName) {
    // Hide all sections
    tagSections.forEach(section => {
      section.hidden = true;
    });
    
    // Show selected section
    const targetSection = document.getElementById(tagName);
    if (targetSection) {
      targetSection.hidden = false;
      
      // Update button states
      tagButtons.forEach(button => {
        const buttonTag = button.getAttribute('data-tag');
        const isActive = buttonTag === tagName;
        button.setAttribute('aria-pressed', isActive);
      });
      
      // Update URL without page reload
      if (history.pushState) {
        history.pushState(null, null, '#' + tagName);
      }
    }
  }
  
  function showAllTags() {
    tagSections.forEach(section => {
      section.hidden = false;
    });
    
    tagButtons.forEach(button => {
      button.setAttribute('aria-pressed', 'false');
    });
  }
  
  // Set up click handlers
  tagButtons.forEach(button => {
    button.addEventListener('click', function() {
      const tagName = this.getAttribute('data-tag');
      const isPressed = this.getAttribute('aria-pressed') === 'true';
      
      if (isPressed) {
        // If already pressed, show all tags
        showAllTags();
        if (history.pushState) {
          history.pushState(null, null, window.location.pathname);
        }
      } else {
        // Show only this tag
        showTag(tagName);
      }
    });
  });
  
  // Check for hash on page load
  window.addEventListener('load', function() {
    if (window.location.hash) {
      const tag = window.location.hash.substring(1);
      const targetButton = document.querySelector(`[data-tag="${tag}"]`);
      if (targetButton) {
        showTag(tag);
      }
    }
  });
  
  // Handle hash changes
  window.addEventListener('hashchange', function() {
    const tag = window.location.hash.substring(1);
    if (tag) {
      showTag(tag);
    } else {
      showAllTags();
    }
  });
})();
</script>
