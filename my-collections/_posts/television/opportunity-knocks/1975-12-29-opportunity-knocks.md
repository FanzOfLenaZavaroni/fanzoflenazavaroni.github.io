---
layout: post
title: Opportunity Knocks &#124; Variety Club Award Show &#124; 29 December 1975
maintitle: Opportunity Knocks
subtitle: Variety Club Award Show (1975)
description: Lena appears as last year's winner, to present the award to the 1975 recipient, The Frank Jennings Syndicate.
post_description: Lena appears as last year's winner, to present the award to the 1975 recipient, The Frank Jennings Syndicate.
categories: [Television-Thames, Opportunity Knocks, Hughie Green, OnThisDay29December]
last_modified_at: 29 December 2026
---

{% assign tb_posts = site.categories["Opportunity Knocks"] | sort: "date" %}

{% assign index = nil %}

{% for p in tb_posts %}
  {% if p.url == page.url %}
    {% assign index = forloop.index0 %}
  {% endif %}
{% endfor %}

{% assign prev_index = index | minus: 1 %}
{% assign next_index = index | plus: 1 %}

{% assign prev = nil %}
{% assign next = nil %}

{% if prev_index >= 0 %}
  {% assign prev = tb_posts[prev_index] %}
{% endif %}

{% if next_index < tb_posts.size %}
  {% assign next = tb_posts[next_index] %}
{% endif %}

<div style="background-color: #f3f3f3; padding: 10px; border-radius: 5px; text-align: center; display: flex; justify-content: space-evenly;">

  {% if prev %}
    <a href="{{ prev.url }}">« Previous Episode</a>
  {% else %}
    <span style="visibility:hidden;">« Previous Episode</span>
  {% endif %}

  {% if next %}
    <a href="{{ next.url }}">Next Episode »</a>
  {% else %}
    <span style="visibility:hidden;">Next Episode »</span>
  {% endif %}

</div>

<br />

<p>Lena appears as last year's winner, to present the award to the 1975 recipient, The Frank Jennings Syndicate.</p>

<h2 id="infobox1"><a href="#infobox1">Cast</a></h2>

<ul>
<li><strong>Presenter:</strong> Hughie Green</li>
<li><strong>On screen participant:</strong> Lena Zavaroni</li>
<li><strong>On screen participant:</strong> Champagne</li>
<li><strong>On screen participant:</strong> Wayne King</li>
<li><strong>On screen participant:</strong> Tammy Jones</li>
<li><strong>On screen participant:</strong> Tony Monopoly</li>
<li><strong>On screen participant:</strong> Pam Ayres</li>
<li><strong>On screen participant:</strong> The Frank Jennings Syndicate</li>
<li><strong>On screen participant:</strong> Tom O'Connor</li>
<li><strong>On screen participant:</strong> The Wimbledon Lyric Players</li>
</ul>

<h2 id="infobox2"><a href="#infobox2">Crew</a></h2>

<ul>
<li><strong>Programme associate:</strong> Doris Barry</li>
<li><strong>Programme associate:</strong> Len Marten</li>
<li><strong>Executive producer:</strong> Jack Andrews</li>
<li><strong>Designer:</strong> Bill Laslett</li>
<li><strong>Producer:</strong> Keith Beckett</li>
<li><strong>Director:</strong> Keith Beckett</li>
<li><strong>Musical accompaniment:</strong> Bob Sharples And his Music</li>
</ul>

