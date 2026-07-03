---
layout: page
title: "Projekte zu Daten, KI und Security"
display_title: Portfolio
description: "Ausgewählte Projekte und Beiträge aus den Bereichen Daten, KI und Security."
permalink: portfolio
page_id: portfolio
lang: de
exclude_from_nav: true
nav-order: 3
nav_title: Portfolio
---

    {%- if site.posts.size > 0 -%}
    <div class="container mx-auto px-2 py-4">
    {% for post in site.posts %}
        {% include post_block.html %}
    {% endfor %}
    </div>
    {%- endif -%}