## Menu active class (no javascript)
By @o-l-e

Found a way of adding active class to menu items even when at a lower children level using the is_current variable in Stacey 3. Note that i am not rendering the sub levels as lists, only adding an "active" class to the top level menu link (Projects), even if in a deeper level within "Projects". Adding the active class partial to lower levels will also work. 

To explain:
If you are inside "/projects", it will add active class to Projects. If you are in "/projects/project-1/" or at a lower level, it will add active class to Projects (unless you add the active-class.html to a lower level).

Example markup for the menu:

	<div id="menu">
	    {% for child in page.root %}
	    <ol>
	        <li><a{% include "partials/navigation/active-class.html" %} href="{{child.url}}">{{child.title}}</a></li>
	    </ol>
	    {% endfor %}
	</div>

Then create a partial as referenced in the link tag above named 'partials/navigation/active-class.html' (this partial works similar to the children.html looped partial:

	{% if child.is_current %} class="active"{% endif %}{% for child in child.children %}{% include 'partials/navigation/active-class.html' with { 'page' : child } %}{% endfor %}

Now style the active class in your CSS and jump with joy:

	#menu .active { font-style: italic; }
