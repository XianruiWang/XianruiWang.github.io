---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% assign publications = site.publications | sort: 'year' | reverse %}
{% assign papers = publications | where_exp: 'work', "work.kind != 'patent'" %}
{% for work in papers %}
{% if work.year != previous_year %}
<h2 class="archive__subtitle">{{ work.year }}</h2>
{% assign previous_year = work.year %}
{% endif %}
{% include publication.html work=work listing=true %}
{% endfor %}

{% assign patents = publications | where: 'kind', 'patent' %}
{% if patents.size > 0 %}
<h2 class="archive__subtitle">Patents</h2>
{% for work in patents %}
{% include publication.html work=work listing=true %}
{% endfor %}
{% endif %}
