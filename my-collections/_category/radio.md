---
layout: post-no-comments-no-date
title: Radio Broadcasts
maintitle: Radio Broadcasts
---

{% assign Rad_names = "" | split: "" %}
{% for cat in site.categories %}
  {% if cat[0] contains "Radio-" %}
    {% assign Rad_names = Rad_names | push: cat[0] %}
  {% endif %}
{% endfor %}

{% assign sorted_Rad_names = Rad_names | sort_natural %}

{% for name in sorted_Rad_names %}
  {% assign Rad = name | split: "Radio-" | last %}
  <h2 id="{{ Rad | slugify }}"><a href="#{{ Rad | slugify }}">{{ Rad }}</a></h2>
  
  <ul>
    {% assign category_posts = site.categories[name] | sort: "date" %}
    {% for post in category_posts %}
      <li>
        <a href="{{ post.url }}">{{ post.date | date: "%Y-%m-%d" }} - {{ post.maintitle }}{{ post.suffix }}</a>
      </li>
    {% endfor %}
  </ul>
{% endfor %}

