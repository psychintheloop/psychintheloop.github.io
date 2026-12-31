---
title: "Śmieszki"
permalink: /memy/
layout: single
author_profile: false
gallery:
  - url: /assets/images/memy/lud.jpg
    image_path: /assets/images/memy/lud.jpg
    alt: "Demotywator z ilustracją tłumu ludzi leżących na brukowanym chodniku miejskiej ulicy. Podpis: LUD NA CHODNIKU – ortografia ma znaczenie."
    title: "Lud na chodniku – ortografia ma znaczenie"
  - url: /assets/images/memy/zubr.jpg
    image_path: /assets/images/memy/zubr.jpg
    alt: "Demotywator przedstawiający mosiężną wagę szalkową: na lewej szalce stoi żubr, a na prawej wielka piramida puszek piwa Żubr. Podpis: 1 ŻUBR ≈ 1200 ŻUBRÓW – matematyka nie kłamie."
    title: "1 Żubr ≈ 1200 Żubrów – matematyka nie kłamie"
  - url: /assets/images/memy/swieta.jpg
    image_path: /assets/images/memy/swieta.jpg
    alt: "Demotywator z ilustracją hakerów w kapturach i świątecznych swetrach siedzących przed komputerami w udekorowanym na Boże Narodzenie biurze, wysyłających podejrzane pliki jak prezenty. Podpis: CORAZ BLIŻEJ ŚWIĘTA – W święta liczba cyberataków rośnie średnio o 30–40%."
    title: "Coraz bliżej święta – w święta liczba cyberataków rośnie średnio o 30-40%"
---

Rysować nie umiem, ale umiem myśleć. Zrobiłam więc z AI uczciwy podział ról: ja odpowiadam za warstwę poznawczą, a algorytm trzyma kredki.

{% for item in page.gallery %}
<figure style="margin-bottom: 2.5em; text-align: center;">
  <a href="{{ item.url | relative_url }}">
    <img src="{{ item.image_path | relative_url }}" alt="{{ item.alt }}" style="max-width: 100%; height: auto; border-radius: 6px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);">
  </a>
  {% if item.title %}
    <figcaption style="margin-top: 0.6em; font-size: 0.9em; opacity: 0.85;">{{ item.title }}</figcaption>
  {% endif %}
</figure>
{% endfor %}

