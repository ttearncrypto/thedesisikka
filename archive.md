---
layout: default
permalink: /archive/
title: "Archive"
description: "Every story The DESI Sikka has published, grouped by month and listed newest first."
last_modified_at: '2026-10-01'
---
<div class="meta-strip compact">
  <span>Archive</span>
  <span>{{ site.posts.size }} stories</span>
</div>

<section class="section shell" style="padding-top:2rem;">
  <header class="page-intro">
    <span class="mono-label">Archive</span>
    <h1 class="page-title">Every story we have published.</h1>
    <p class="page-sub">All {{ site.posts.size }} stories, grouped by month and newest first.</p>
  </header>

  {% if site.posts.size > 0 %}
    {% assign by_month = site.posts | group_by_exp: "post", "post.date | date: '%Y-%m'" %}
    {% for m in by_month %}
      <div class="archive-group" id="m-{{ m.name }}">
        <h2 class="archive-year">{{ m.items[0].date | date: '%B %Y' }} <span class="archive-count">({{ m.items.size }})</span></h2>
        <ul class="archive-list">
          {% for post in m.items %}
            <li>
              <a href="{{ post.url | relative_url }}">
                <time class="archive-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%b %-d' }}</time>
                <span class="archive-title">{{ post.title | escape }}</span>
              </a>
            </li>
          {% endfor %}
        </ul>
      </div>
    {% endfor %}
  {% else %}
  <p class="empty-note">The archive fills as stories publish. Check back soon.</p>
  {% endif %}
</section>
