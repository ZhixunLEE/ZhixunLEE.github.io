<ul class="pub-list">
{% for link in site.data.publications.main %}
  <li class="pub-item">
    <div class="pub-body">
      <div class="pub-title"><a href="{{ link.pdf | default: '#' }}" target="_blank" rel="noopener">{{ link.title }}</a></div>
      <div class="pub-authors">{{ link.authors }}</div>
      <div class="pub-venue"><em>{{ link.conference }}</em>{% if link.conference_short %} <span class="pub-tag">· {{ link.conference_short }}</span>{% endif %}</div>
      <div class="pub-links">
        {% if link.pdf %}<a class="paper-link" href="{{ link.pdf }}" target="_blank" rel="noopener">[Paper]</a>{% endif %}
        {% if link.code %}<a class="code-link" href="{{ link.code }}" target="_blank" rel="noopener">[Code]</a>{% endif %}
        {% if link.talk %}<a class="model-link" href="{{ link.talk }}" target="_blank" rel="noopener">[Talk]</a>{% endif %}
        {% if link.page %}<a class="model-link" href="{{ link.page }}" target="_blank" rel="noopener">[Project Page]</a>{% endif %}
        {% if link.blog %}<a class="blog-link" href="{{ link.blog }}" target="_blank" rel="noopener">[Blog]</a>{% endif %}
        {% if link.blogcn %}<a class="blog-link" href="{{ link.blogcn }}" target="_blank" rel="noopener">[Blog (CN)]</a>{% endif %}
        {% if link.bibtex %}<a class="code-link" href="{{ link.bibtex }}" target="_blank" rel="noopener">[BibTeX]</a>{% endif %}
        {% if link.notes %}<span class="pub-note">{{ link.notes }}</span>{% endif %}
      </div>
    </div>
  </li>
{% endfor %}
</ul>