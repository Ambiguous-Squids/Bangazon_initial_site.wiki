# Templates¶


* A template is simply a text file. It can generate any text-based format (HTML, XML, CSV, etc.).

* A template contains variables, which get replaced with values when the template is evaluated, and tags, which control the logic of the template.

## Example of a basic template
```{% extends "base_generic.html" %}

{% block title %}{{ section.title }}{% endblock %}

{% block content %}
<h1>{{ section.title }}</h1>

{% for story in story_list %}
<h2>
  <a href="{{ story.get_absolute_url }}">
    {{ story.headline|upper }}
  </a>
</h2>
<p>{{ story.tease|truncatewords:"100" }}</p>
{% endfor %}
{% endblock %}```

