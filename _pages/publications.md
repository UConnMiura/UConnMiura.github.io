---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

<section class="selected-papers" aria-labelledby="selected-papers">
  <header>
    <h2 id="selected-papers">Selected papers</h2>
    <a class="scholar-link" href="https://scholar.google.com/citations?hl=en&amp;user=exp-VHgAAAAJ&amp;view_op=list_works&amp;sortby=pubdate">
      <i class="fas fa-graduation-cap" aria-hidden="true"></i>
      All publications on Google Scholar
      <i class="fas fa-external-link-alt" aria-hidden="true"></i>
    </a>
  </header>

  {% for paper in site.data.selected_papers %}
  <article id="{{ paper.id }}" aria-labelledby="{{ paper.id }}-title">
    <a class="paper-preview" href="{{ paper.url }}" aria-labelledby="{{ paper.id }}-title">
      <span{% if paper.preview_height %} style="aspect-ratio: {{ paper.width }} / {{ paper.preview_height }}"{% endif %}>
        <img src="{{ '/images/publications/' | append: paper.image | relative_url }}"
             width="{{ paper.width }}" height="{{ paper.height }}" alt="{{ paper.title | escape }}">
      </span>
    </a>
    <div class="paper-info">
      <p class="paper-meta">
        <time datetime="{{ paper.date }}">{{ paper.date | date: "%B %-d, %Y" }}</time>
        {% if paper.open_access %}<span><i class="fas fa-lock-open" aria-hidden="true"></i> Open access</span>{% endif %}
      </p>
      <h3 id="{{ paper.id }}-title">{{ paper.title | escape }}</h3>
      <p class="paper-citation"><cite>{{ paper.journal | escape }}</cite> <strong>{{ paper.volume }}</strong>, {{ paper.article }}</p>
      <p class="paper-authors">{{ paper.authors | escape }}</p>
      <p class="paper-summary">{{ paper.summary | escape }}</p>
      <a class="paper-link" href="{{ paper.url }}" aria-label="Read article in {{ paper.journal | escape }}, {{ paper.volume }}, {{ paper.article }}">Read article <i class="fas fa-external-link-alt" aria-hidden="true"></i></a>
    </div>
  </article>

  {% if paper.reanalysis %}
  {% assign report = paper.reanalysis %}
  <section class="related-reanalysis" id="{{ paper.id }}-reanalysis" aria-labelledby="{{ paper.id }}-report-title">
    <p class="report-label">Related reanalysis</p>
    <h3 id="{{ paper.id }}-report-title">{{ report.title | escape }}</h3>
    <p class="paper-authors">{{ report.author | escape }}</p>
    <a class="report-figure" href="{{ report.url }}">
      <img src="{{ '/images/publications/' | append: report.image | relative_url }}"
           width="{{ report.width }}" height="{{ report.height }}" alt="{{ report.alt | escape }}">
    </a>
    <div class="report-links">
      <a class="paper-link" href="{{ report.url }}">Read reanalysis <i class="fas fa-external-link-alt" aria-hidden="true"></i></a>
      <a href="{{ report.repository }}"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
    </div>
    <details>
      <summary>Figure text</summary>
      <ol>
        {% for step in report.steps %}<li>{{ step | escape }}</li>{% endfor %}
      </ol>
    </details>
  </section>
  {% endif %}
  {% endfor %}
</section>
