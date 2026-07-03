---
layout: page
title: "Notes on Data, AI and Security"
display_title: Notes
description: "Notes and posts on data, AI, security, and infrastructure."
permalink: blog
page_id: blog
lang: en
nav-order: 1
nav_title: Notes
---


    {%- if site.posts.size > 0 -%}
    <div class="container mx-auto px-2 py-4">
    {% for post in site.posts %}
        {% include post_block.html %}
    {% endfor %}
    </div>
    {%- endif -%}

<a href="{{ site.url }}/feed.xml">feed.xml</a>
