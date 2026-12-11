{% assign cats = "Large Language Models|Data Mining|AI for Science" | split: "|" %}
<div class="hl-tabs" role="tablist" aria-label="Research areas">
  {% for cat in cats %}
  {% assign slug = cat | slugify %}
  <button class="hl-tab{% if forloop.first %} active{% endif %}" type="button" role="tab"
          aria-selected="{% if forloop.first %}true{% else %}false{% endif %}"
          data-hl-tab="hl-{{ slug }}">{{ cat }}</button>
  {% endfor %}
</div>
{% for cat in cats %}
{% assign slug = cat | slugify %}
{% assign items = site.data.research.main | where: "category", cat %}
<div class="hl-panel" id="hl-{{ slug }}" role="tabpanel"{% unless forloop.first %} hidden{% endunless %}>
  {% if items.size > 0 %}
  <ul class="hl-list">
    {% for item in items %}
    <li class="hl-item">
      {% if item.image %}
      <a class="hl-thumb-link" href="{{ item.paper | default: item.page | default: '#' }}" target="_blank" rel="noopener" tabindex="-1" aria-hidden="true">
        <img class="hl-thumb" src="{{ item.image }}" alt="" loading="lazy">
      </a>
      {% endif %}
      <div class="hl-body">
        <h4 class="hl-title">{{ item.title }}</h4>
        <p class="hl-desc">{{ item.description }}</p>
        {% if item.notes %}<p class="hl-note">{{ item.notes }}</p>{% endif %}
        {% if item.paper or item.code or item.page or item.model or item.blog %}
        <div class="hl-links">
          {% if item.paper %}<a class="paper-link" href="{{ item.paper }}" target="_blank" rel="noopener">[Paper]</a>{% endif %}
          {% if item.code %}<a class="code-link" href="{{ item.code }}" target="_blank" rel="noopener">[Code]</a>{% endif %}
          {% if item.model %}<a class="model-link" href="{{ item.model }}" target="_blank" rel="noopener">[Model]</a>{% endif %}
          {% if item.page %}<a class="model-link" href="{{ item.page }}" target="_blank" rel="noopener">[Project Page]</a>{% endif %}
          {% if item.blog %}<a class="blog-link" href="{{ item.blog }}" target="_blank" rel="noopener">[Blog]</a>{% endif %}
        </div>
        {% endif %}
      </div>
    </li>
    {% endfor %}
  </ul>
  {% else %}
  <p class="hl-empty">Selected works coming soon.</p>
  {% endif %}
</div>
{% endfor %}