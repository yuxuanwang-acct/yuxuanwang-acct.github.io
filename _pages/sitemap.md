---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

<p>Pages and academic content on this site. An <a href="{{ '/sitemap.xml' | relative_url }}">XML sitemap</a> is also available.</p>

<h2>Pages</h2>
<ul>
<li><a href="{{ '/' | relative_url }}">Home</a></li>
{% for link in site.data.navigation.main %}
<li><a href="{{ link.url | relative_url }}">{{ link.title | escape }}</a></li>
{% endfor %}
<li><a href="{{ '/terms/' | relative_url }}">Terms and Privacy Policy</a></li>
</ul>

{% if site.publications.size > 0 %}
<h2>Publications</h2>
<ul>
{% for post in site.publications %}
{% unless post.sitemap == false or post.published == false %}
<li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
{% endunless %}
{% endfor %}
</ul>
{% endif %}

{% if site.teaching.size > 0 %}
<h2>Courses</h2>
<ul>
{% for post in site.teaching %}
{% unless post.sitemap == false or post.published == false %}
<li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
{% endunless %}
{% endfor %}
</ul>
{% endif %}
