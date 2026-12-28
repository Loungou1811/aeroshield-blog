---
layout: page
title: Use case archive
description: Every AeroShield cold-weather cockpit use case — holdover time, altimetry correction, fuel temperature, contamination walkaround, runway advisor and more.
permalink: /archive/
---

Every AeroShield use case published so far, newest first. One winter-ops
workflow a day, with each feature shown in context — and every calculation
available offline in
[AeroShield: Cold Weather EFB](https://play.google.com/store/apps/details?id=com.aviapps.aeroshield).

<ul>
{% for post in site.posts %}
  <li>{{ post.date | date: "%b %-d, %Y" }} —
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
