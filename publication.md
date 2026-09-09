---
layout: page
title: Publications
slug: /publication
---

{%- assign publications = site.data.publications -%}
{%- if publications == nil -%}
{%- assign publications = "" | split: "" -%}
{%- endif -%}
{%- assign publications = publications | sort: "year" | reverse -%}

{%- assign years = publications | map: "year" | uniq -%}
{%- for year in years %}

<h2 class="pub-year">{{ year }}</h2>

{%- for pub in publications -%}
{%- if pub.year == year %}
{% include publication-item.html pub=pub %}
{%- endif -%}
{%- endfor -%}
{%- endfor %}
