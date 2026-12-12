---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% assign publications = site.publications | sort: 'year' | reverse %}
{% assign papers = publications | where_exp: 'work', "work.kind != 'patent'" %}
{% assign patents = publications | where: 'kind', 'patent' %}
{% assign years = papers | group_by: 'year' %}
<div class="publication-index">
  <div class="publication-index__summary">
    <p>{{ papers.size }} papers <span aria-hidden="true">·</span> {{ patents.size }} patent publications</p>
    {% if site.author.googlescholar %}
    <a href="{{ site.author.googlescholar | escape }}">Google Scholar <span aria-hidden="true">↗</span></a>
    {% endif %}
  </div>
  <nav class="publication-index__nav" aria-label="Jump to publications by year">
    <span aria-hidden="true">Jump to</span>
    {% for group in years %}<a href="#year-{{ group.name }}">{{ group.name }}</a>{% endfor %}
    {% if patents.size > 0 %}<a href="#patents">Patents</a>{% endif %}
  </nav>
  {% for group in years %}
  <section class="publication-group" aria-labelledby="year-{{ group.name }}">
    <h2 class="archive__subtitle publication-group__heading" id="year-{{ group.name }}">{{ group.name }}</h2>
    <div class="publication-group__records">
      {% for work in group.items %}{% include publication.html work=work listing=true %}{% endfor %}
    </div>
  </section>
  {% endfor %}
  {% if patents.size > 0 %}
  <section class="publication-group" aria-labelledby="patents">
    <h2 class="archive__subtitle publication-group__heading" id="patents">Patents</h2>
    <div class="publication-group__records">
      {% for work in patents %}{% include publication.html work=work listing=true %}{% endfor %}
    </div>
  </section>
  {% endif %}
</div>
