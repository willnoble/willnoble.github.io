---
layout: default
title: About Me
---

# About Me

I'm Will Noble. I was born in Uruguay, grew up in northern Canada, and eventually found my way to Encinitas, California, where I live with my wife, our son, and our black Labrador, Kobe.

I'm naturally curious, analytical, and occasionally stubborn. I like understanding how things work, questioning conventional wisdom, and figuring out whether there's a better way to do something. I rarely take things at face value, and I've been known to spend considerably more time researching a purchase than the purchase probably warrants.

## Life Outside of Work

I'm happiest outdoors. Whether it's deep-sea fishing, scuba diving, skiing, running, hiking, camping, or exploring an unfamiliar dirt road, I've always had a healthy appetite for adventure. I particularly enjoy places where there's no cell reception, no crowds, plenty of animals, and no itinerary.

The ocean is one of the reasons I love living in Southern California, although part of me will always appreciate the wilderness and solitude of northern Canada.

I'm also a lifelong tinkerer. Home automation, electronics, technology, woodworking, and DIY projects keep me busy. If something breaks, my first instinct is to take it apart and understand why. Sometimes this saves me money. Sometimes it just gives me an excuse to buy another tool.

## What I Do

Professionally, I work at the intersection of technology, business, and investment management. Much of my career has involved solving complex problems, improving processes, and helping people translate ideas into practical solutions.

I take pride in doing a thorough job, but my career doesn't define me. I'm far more interested in the experiences I collect, the things I learn, and the people I share my life with.

## Why This Website?

This is my little corner of the internet. A place to document projects, share experiences, explore ideas, express opinions, and occasionally go down a rabbit hole that someone else might find useful.

There's no particular niche or grand strategy behind it. Just the things that interest me, the questions I'm trying to answer, and whatever happens along the way.

## Still Exploring

I'm still curious, still exploring, and still figuring things out. I hope that never changes.

{% if site.posts.size > 0 %}
## Latest Posts

<ul class="post-list">
{% for post in site.posts limit:5 %}
  <li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%b %-d, %Y' }}</time> <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>

<p><a href="{{ '/blog/' | relative_url }}">All posts &rarr;</a></p>
{% endif %}
