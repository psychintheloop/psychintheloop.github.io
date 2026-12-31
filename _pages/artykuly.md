---
title: "Artykuły"
permalink: /artykuly/
layout: single
author_profile: false
---

<p style="font-size: 1.25em; line-height: 1.5; margin-bottom: 1.5em;">
  Naukowy żargon przełożony na ludzki język: o czym było badanie, co z niego wynika i co z tym zrobić w prawdziwym życiu.
</p>

{% assign sorted_articles = site.artykuly | sort: "date" | reverse %}
{% for item in sorted_articles %}
  <article style="margin-bottom: 1.8em; padding-bottom: 1.2em; border-bottom: 1px solid rgba(128,128,128,0.25);">
    <h2 style="margin-top: 0; margin-bottom: 0.2em;">
      <a href="{{ item.url | relative_url }}">{{ item.title }}</a>
    </h2>
    {% if item.paper_source %}
      <p style="font-size: 0.85em; opacity: 0.75; margin-bottom: 0.5em;">{{ item.paper_source }}</p>
    {% endif %}
    <p style="margin-bottom: 0;">{{ item.excerpt | strip_html | truncatewords: 35 }}</p>
  </article>
{% endfor %}
