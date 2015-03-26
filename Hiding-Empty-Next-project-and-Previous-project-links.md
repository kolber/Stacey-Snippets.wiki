By @pbatts

<h3>Hiding Empty 'Next project' and 'Previous project' Links</h3>

In Stacey V3.0.0 the first project page in a collection will display and empty `Previous project` link. And the last project page in a collection will display and empty `Next project` link. This will hide those links.

Replace the contents of `templates/partials/next-page.html` with:

    {% if page.is_last %}
    <p>&nbsp;</p>
    {% else %}
    {% for sibling in page.next_sibling %}
      <p><a href="{{ sibling.url }}">Next project</a>: &rarr; {{ sibling.title }}</p>
    {% endfor %}
    {% endif %}

And

Replace the contents of `templates/partials/previous-page.html` with:

    {% if page.is_first %}
    <p>&nbsp;</p>
    {% else %}
    {% for sibling in page.previous_sibling %}
      <p><a href="{{ sibling.url }}">Previous project</a>: &larr; {{ sibling.title }}</p>
    {% endfor %}
    {% endif %}
