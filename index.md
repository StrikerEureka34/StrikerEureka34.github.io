---
layout: default
---
<div class="home" markdown="1">

# Ayush Kumar

I'm a developer and AI engineer. I write here about things I build and tech I figure out along the way. The code is on [GitHub](https://github.com/StrikerEureka34), and I'm on [LinkedIn](https://linkedin.com/in/ayush-kumar-607a382a5) too.

## <span class="prompt">$</span> ls posts/

<ul>
{% assign posts = site.entries | sort: "date" | reverse %}
{% for post in posts %}
  <li><a href="{{ post.url }}">{{ post.title }}</a>. {{ post.description }} <span class="small">{{ post.date | date: "%-d %b %Y" }}</span></li>
{% endfor %}
</ul>

<p><span class="prompt">$</span> <span class="cursor"></span></p>

</div>
