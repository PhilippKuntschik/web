---
layout: page
title: "Notizen zu Daten, KI und Security"
display_title: Notes
description: "Notizen und Beiträge zu Daten, KI, Security und Infrastruktur."
permalink: blog
page_id: blog
lang: de
nav-order: 1
nav_title: Blog
---


    {%- if site.posts.size > 0 -%}
    <div class="container mx-auto px-2 py-4">
    {% for post in site.posts %}
        {% include post_block.html %}
    {% endfor %}
    </div>
    {%- endif -%}

<a href="{{ site.url }}/feed.xml">feed.xml</a>