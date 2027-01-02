{%- comment -%} Papers live in _data/publications.yml; edit that file, not this one. {%- endcomment -%}
<section id="publications" class="section-card">
  <h2 class="section-heading">Selected Publications</h2>
  <p class="section-note">* equal contribution</p>
  <ol class="pub-list">
    {% for pub in site.data.publications %}{% if pub.selected %}
    <li class="pub-row">
      <a class="pub-thumb" href="{{ pub.url }}" tabindex="-1"><img src="{{ pub.image }}" alt="{{ pub.image_alt }}" loading="lazy" width="660" height="412"></a>
      <div>
        <h3 class="pub-title"><a href="{{ pub.url }}">{{ pub.title }}</a></h3>
        <p class="pub-authors">{{ pub.authors }}</p>
        <p class="pub-summary">{{ pub.summary }}</p>
        <p class="pub-links"><span class="pub-venue">{{ pub.venue }}</span>{% for link in pub.links %}<a href="{{ link.url }}">{{ link.name }}</a>{% endfor %}</p>
      </div>
    </li>
    {% endif %}{% endfor %}
  </ol>
</section>

<section id="all-publications" class="section-card">
  <h2 class="section-heading">All Publications</h2>
  {% assign years = site.data.publications | group_by: "year" %}
  {% for group in years %}
  <div class="pub-year">
    <h3>{{ group.name }}</h3>
    <ol class="pub-compact">
      {% for pub in group.items %}
      <li>
        <p class="pub-title"><a href="{{ pub.url }}">{{ pub.title }}</a>{% if pub.title_2 %}<br><a href="{{ pub.url_2 }}">{{ pub.title_2 }}</a>{% endif %}</p>
        <p class="pub-authors">{{ pub.authors }}</p>
        <p class="pub-links"><span class="pub-venue">{{ pub.venue }}</span>{% for link in pub.links %}<a href="{{ link.url }}">{{ link.name }}</a>{% endfor %}</p>
      </li>
      {% endfor %}
    </ol>
  </div>
  {% endfor %}
  <div class="pub-year" id="patents">
    <h3>Patent</h3>
    <ol class="pub-compact">
      <li>
        <p class="pub-title"><a href="https://patents.google.com/patent/US12417620B2/en">System and Method of Training Vision Transformer on Small-Scale Datasets</a></p>
        <p class="pub-authors"><strong>Hanan Gani</strong>, Muzammal Naseer, Mohammad Yaqub</p>
        <p class="pub-links"><span class="pub-venue">US 12,417,620 B2, granted 2025</span></p>
      </li>
    </ol>
  </div>
</section>
