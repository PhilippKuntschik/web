---
layout: page
title: "Projects in Data, AI & Security"
display_title: Portfolio
description: "Selected projects and posts in data, AI, and security."
permalink: portfolio
page_id: portfolio
lang: en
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
