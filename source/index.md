---
title: Home
permalink: /
---

# {{ site.title }}

{% assign ps = site.pages | where_exp: "p", "p.nav_order" | sort: "nav_order" %}
{%- for p in ps %}
- [{{ p.title }}]({{ p.url | relative_url }})
{%- endfor %}
