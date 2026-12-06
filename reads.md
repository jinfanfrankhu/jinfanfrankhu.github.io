---
layout: page
title: Reads
permalink: /reads/
description: "Books, essays, and papers Jinfan Frank Hu has read, sorted by topic."
---
<div class="tag-hub">
  <div id="tag-buttons"></div>
  <p id="tag-status" class="tag-status" aria-live="polite"></p>

  {% assign reads = site.data.reads %}
  {% if reads and reads.size > 0 %}
  <ul id="reads-list">
    {% for item in reads %}
      {% assign doc = nil %}
      {% if item.notes %}{% assign doc = site.reads | where: "slug", item.notes | first %}{% endif %}
      <li class="read-item" data-tags='{{ item.tags | default: empty | jsonify | escape }}'>
        <div class="read-head">
          {% if doc %}
            <a class="read-title" href="{{ doc.url | relative_url }}">{{ item.title }}</a>
          {% elsif item.url %}
            <a class="read-title" href="{{ item.url }}" target="_blank" rel="noopener">{{ item.title }}</a>
          {% else %}
            <span class="read-title">{{ item.title }}</span>
          {% endif %}
          {% if item.type %}<span class="read-type">{{ item.type }}</span>{% endif %}
        </div>
        {% if item.author or item.year or item.read or doc %}
        <span class="read-meta">
          {%- if item.author -%}{{ item.author }}{%- endif -%}
          {%- if item.year -%}{% if item.author %}, {% endif %}{{ item.year }}{%- endif -%}
          {%- if item.read -%}{% if item.author or item.year %} &middot; {% endif %}read {{ item.read }}{%- endif -%}
          {%- if doc -%}{% if item.author or item.year or item.read %} &middot; {% endif %}<a href="{{ doc.url | relative_url }}">my notes</a>{% if item.url %} &middot; <a href="{{ item.url }}" target="_blank" rel="noopener">source</a>{% endif %}{%- endif -%}
        </span>
        {% endif %}
        {% if item.note %}<p class="read-note">{{ item.note }}</p>{% endif %}
      </li>
    {% endfor %}
  </ul>
  {% else %}
  <p class="read-empty">Nothing on the shelf yet.</p>
  {% endif %}
</div>

{% include tag-filter.html %}

<script>
(function() {
  const items = Array.from(document.querySelectorAll('#reads-list .read-item')).map(li => ({
    el: li,
    tags: JSON.parse(li.dataset.tags || '[]')
  }));

  TagFilter({
    container: document.getElementById('tag-buttons'),
    status: document.getElementById('tag-status'),
    items: items,
    render: shown => {
      const visible = new Set(shown);
      items.forEach(it => { it.el.hidden = !visible.has(it); });
    },
    noun: ['read', 'reads']
  });
})();
</script>
