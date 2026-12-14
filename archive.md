---
layout: page
title: Archive
permalink: /archive/
---

Browse all posts from the start. 

---

<div class="posts">
  {% assign sorted_posts = site.posts | sort: 'date' %}
  {% for post in sorted_posts %}
  <div class="post post-listing">
    {% include post-thumbnail.html post=post %}
    <div class="post-summary">
    <h2 class="post-title">
      <a href="{{ post.url }}">
        {{ post.title }}
      </a>
    </h2>
    <span class="post-date">{{ post.date | date_to_string }}</span>
    {{ post.excerpt | strip_html | truncatewords: 30 }}
    <br />
    <a href="{{ post.url }}" class="read-more">&gt; Read more</a>
    </div>
  </div>
  <hr />
  {% endfor %}
</div>

[Back to Home]({{ site.baseurl }})
