---
permalink: /engineering-notes/
title: "Mühendislik Notları"
excerpt: "Akışkanlar dinamiği, yapısal analiz ve kodlama üzerine teknik notlar."
author_profile: false
classes: genis
---

<div class="notes-grid">
  {% for post in site.posts %}
    <article class="note-card">
      <a href="{{ post.url | relative_url }}" class="note-link">
        <div class="note-meta">
          <span class="note-date">{{ post.date | date: "%d.%m.%Y" }}</span>
        </div>
        
        <h3 class="note-title">{{ post.title }}</h3>
        
        <div class="note-excerpt">
          {{ post.excerpt | strip_html | truncate: 120 }}
        </div>
      </a>

      <div class="note-footer">
        {% if post.tags.size > 0 %}
          {% for tag in post.tags limit:3 %}
            <span class="note-tag">#{{ tag }}</span>
          {% endfor %}
        {% else %}
           <span class="note-tag">#Mühendislik</span>
        {% endif %}
      </div>
    </article>
  {% endfor %}
</div>

{% if site.posts.size == 0 %}
  <div style="text-align:center; padding:50px; color:#64748b; border:2px dashed #e2e8f0; border-radius:12px;">
    <h3>Henüz not eklenmemiş.</h3>
    <p>Yakında buraya CFD, FEA ve Python üzerine teknik makaleler eklenecek.</p>
  </div>
{% endif %}
