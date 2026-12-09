---
layout: default
title: Events
permalink: /events/
---



<div class="events-grid" id="event-grid">
  {% for event in site.events %}
    <a href="{{ event.url | relative_url }}" class="event-card" data-status="{{ event.status }}">
      <div class="event-thumb">
        {% if event.images and event.images.size > 0 %}
          <img src="{{ event.images[0].src | relative_url }}" alt="{{ event.images[0].alt | default: event.title }}">
        {% endif %}
      </div>
      <span class="status-badge">{{ event.title }}</span>
      <span class="status-badge status-{{ event.status }}">
            {% case obj.status %}
                {% when "current" %}{{ site.data.translations[page.lang].filter_current }}
                {% when "upcoming" %}{{ site.data.translations[page.lang].filter_upcoming }}
                {% when "past" %}{{ site.data.translations[page.lang].filter_past }}
            {% endcase %}
            </span>
    </a>
  {% endfor %}
</div>

