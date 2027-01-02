{%- comment -%} Papers live in _data/publications.yml; edit that file, not this one. {%- endcomment -%}
<section id="publications" class="section-card">
  <h2 class="section-heading">Publications</h2>
  <p class="section-note">* equal contribution.</p>
  <ol class="pub-list">
    {% for pub in site.data.publications %}
    <li class="pub-row{% if pub.highlight %} pub-highlight{% endif %}">
      <a class="pub-thumb" href="{{ pub.url }}" tabindex="-1">{% if pub.video %}<video src="{{ pub.video }}" poster="{{ pub.image }}" aria-label="{{ pub.image_alt }}" width="480" height="320" autoplay muted loop playsinline></video>{% else %}<img src="{{ pub.image }}" alt="{{ pub.image_alt }}" loading="lazy">{% endif %}</a>
      <div>
        <h3 class="pub-title"><a href="{{ pub.url }}">{{ pub.title }}</a></h3>
        <p class="pub-authors">{{ pub.authors }}</p>
        <p class="pub-links"><span class="pub-venue">{{ pub.venue }}</span>{% for link in pub.links %}{% if link.url %}<a href="{{ link.url }}">{{ link.name }}</a>{% else %}<span class="pub-soon">{{ link.name }}</span>{% endif %}{% endfor %}</p>
        {% if pub.summary %}<p class="pub-summary">{{ pub.summary }}</p>{% endif %}
      </div>
    </li>
    {% endfor %}
  </ol>
</section>
