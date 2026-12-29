---
layout: default
---

I write here about things I build and tech I figure out along the way.

{% assign posts = site.entries | sort: "date" | reverse %}
{% for post in posts %}
### [{{ post.title }}]({{ post.url }})

{{ post.date | date: "%d %b %Y" }}{% if post.description %} · {{ post.description }}{% endif %}
{% endfor %}
