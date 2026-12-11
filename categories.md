---
layout: post-no-comments
title: Categories
maintitle: Categories
subtitle: "Categories for posts that are redirected to external sites or have plain text in the On This Day section or other reasons why you will not normal see them."
permalink: /categories/
add-cats: [Biography Of Lena Zavaroni, Books, Blogs, Magazine#Cash Box, Magazine#Hollywood Reporter, Magazine#Jackie, Magazine#Music Orbe, Magazine#Music Video Week, Magazine#Music Week, Magazine#record business, Magazine#Record and Radio Mirror, Magazine#TVTimes, "Newspaper#Daily Record, Glasgow", Personal Appearances, Redirects To External Website, Redirects To PDF, The Stage and Television Today, Theatre#Grand Theatre Leeds, Newspaper#Sunday Post, Newspaper#Belfast Telegraph, Newspaper#York Press, Private Life, Wordpress, Television#Thames News]
---

{% assign real = site.categories | map: "first" %}
{% assign placeholders = page.add-cats %}
{% assign merged = real | concat: placeholders | uniq %}

{% assign objects = "" | split: "" %}
{% for cat in merged %}
{% assign obj = cat | downcase | append: "::" | append: cat %}
{% assign objects = objects | push: obj %}
{% endfor %}

{% assign sorted = objects | sort %}

<ul>
{% for item in sorted %}
{% assign cat = item | split: "::" | last %}
<li>
<a href="/category/{{ cat | downcase | replace: ' ', '-' | remove: ',' }}">{{ cat }}</a>
</li>
{% endfor %}
</ul>

