---
title: Writing
header: Writing
permalink: /writing
---

<ul>
    {% assign periods = site.writings | group_by: "period" | sort: "name" %}

    {% for period in periods %}
      <li>
        {{ period.name }}
        <ul>
          {% assign writings = period.items | sort: "title" %}
          {% for writing in writings %}
          <li class="writing-item">
            <a href="{{ writing.url | relative_link }}">{{ writing.title }}</a>
          </li>
          {% endfor %}
        </ul>
      </li>
    {% endfor %}
</ul>