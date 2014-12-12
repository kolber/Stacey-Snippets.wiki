By @pbatts

To render a Teaser loop after the initial loop is complete.

    {% block content %}
    {% if page.children %}
    {% for child in page.children %}
        <div>{{ page.root_path }}{{ page.something }}</div>
    {% endfor %}
    {% endif %}
    {% endblock %}
    
    {% if child.duplicate_content.project_z %}
    {% block duplicate_content %}
    {% set page = get(child.duplicate_content.project_z) %}
        <div>{{ page.root_path }}{{ page.info }}</div>
    {% endblock %}
    {% endif %}

To render the Teaser loop within the initial loop.

    {% block content %}
    {% if page.children %}
    {% for child in page.children %}
        <div>{{ page.root_path }}{{ page.something }}</div>
    
    {% if child.duplicate_content.project_z %}
    {% block duplicate_content %}
    {% set page = get(child.duplicate_content.project_z) %}
        <div>{{ page.root_path }}{{ page.info }}</div>
    {% endblock %}
    {% endif %}
    
    {% endfor %}
    {% endif %}
    {% endblock %}
