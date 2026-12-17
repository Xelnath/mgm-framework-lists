---
title: All lists
---
# {{ site.title }}

{{ site.description }}

<div class="grid">
{% assign items = site.lists | sort: "order" %}
{% for l in items %}
  <a class="card" href="{{ l.url | relative_url }}">
    <span class="n">{{ forloop.index }}</span>
    <strong>{{ l.title }}</strong>
    {% if l.summary %}<span>{{ l.summary }}</span>{% endif %}
  </a>
{% endfor %}
</div>
