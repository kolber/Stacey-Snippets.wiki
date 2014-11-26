By @o-l-e

This snippet basically gets one or more specific project/page teasers by placing the following variables with internal links to a page.
I used this so that my colleagues (non-coders) could choose which project they would want to highlight on the index page, for example "selected projects".

The only slight snag (if using more than one teaser) is that i had to manually place numbered teaser variables to achieve it. 
If anyone has any suggestions how to automate this even more, please share.
The snippet was solved with help from others in this issue https://github.com/kolber/stacey/issues/97

Place the following variables in your index.yml or .txt:

	title: Home
	date: Nov 26, 2014

	teaser1: /projects/any-project/
	teaser2: /projects/another-random-project/
	teaser3: /about/

	content: +++
	Content here...
	+++

Then place the following in your index.html: 
   
    {% if page.teaser1 %}
    	{% block teaser1 %}
    	{% set page = get(page.teaser1) %}
			<img src="{{page.thumb.url}}" />
			<h2>{{page.title}}</h2>
			<p>{{page.date}}</p>
    	{% endblock %}
    {% endif %}

	{% if page.teaser2 %}
		{% block teaser2 %}
		{% set page = get(page.teaser2) %}
			<a href="{{page.url}}">
				<img src="{{page.thumb.url}}" />
				<h2>{{page.title}}</h2>
				<p>{{page.date}}</p>
			</a>
		{% endblock %}
	{% endif %}

	{% if page.teaser3 %}
		{% block teaser3 %}
		{% set page = get(page.teaser3) %}
			<a href="{{page.url}}">
	    		<img src="{{page.thumb.url}}" />
	    		<h2>{{page.title}}</h2>
	    		<p>{{page.date}}</p>
    		</a>
		{% endblock %}
	{% endif %}

You can of course use only one teaser, and skip the 2 and 3 and just name the variable "teaser". Or, you can create as many teasers as you want. 

I also tried to simplify it slightly by creating a partial named teaser.html like so:

	<a href="{{page.url}}">
		<img src="{{page.thumb.url}}" />
		<h2>{{page.title}}</h2>
		<p>{{page.date}}</p>
	</a>

This shortened the index.html code a bit:

    {% if page.teaser1 %}
    	{% block teaser1 %}
    	{% set page = get(page.teaser1) %}
			{% include 'partials/teaser.html' %}
    	{% endblock %}
    {% endif %}

	{% if page.teaser2 %}
		{% block teaser2 %}
		{% set page = get(page.teaser2) %}
			{% include 'partials/teaser.html' %}
		{% endblock %}
	{% endif %}

	{% if page.teaser3 %}
		{% block teaser3 %}
		{% set page = get(page.teaser3) %}
			{% include 'partials/teaser.html' %}
		{% endblock %}
	{% endif %}

Hope you find it useful!
