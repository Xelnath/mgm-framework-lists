---
title: All lists
---
# {{ site.title }}

{{ site.description }}

<p class="lead"><a href="{{ '/quick-reference/' | relative_url }}"><strong>MGM quick reference</strong>: all 38 tools in 8 toolboxes, each with its cheat sheet and an exercise</a></p>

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
