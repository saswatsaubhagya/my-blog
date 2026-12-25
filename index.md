---
layout: default
title: "Welcome to Saswat's Tech Blog"
---

<section class="intro">
  <div>
    <h1>Hi, I’m Saswat<span>.</span></h1>
    <p>I’m a full-stack developer writing about web and mobile development, AI tools, and the software I build.</p>
    <div class="contacts">
      <a href="{{ '/about/' | relative_url }}">More about me <span aria-hidden="true">↗</span></a>
      <a aria-label="LinkedIn" href="https://linkedin.com/in/{{ site.linkedin_username }}"><i class="fab fa-linkedin"></i></a>
      <a aria-label="Email" href="mailto:{{ site.email }}"><i class="far fa-envelope"></i></a>
    </div>
  </div>
  <img src="{{ '/assets/computer.svg' | relative_url }}" width="400" height="310" alt="">
</section>

<div class="section-heading">
  <h2>Latest posts</h2>
  {% if site.posts.size > 6 %}
    <a href="{{ '/blog/' | relative_url }}">View all posts <span aria-hidden="true">→</span></a>
  {% endif %}
</div>
{% for post in site.posts limit:6 %}
  {% include post-row.html %}
{% endfor %}
