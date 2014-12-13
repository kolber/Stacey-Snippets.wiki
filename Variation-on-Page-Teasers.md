By @pbatts

This is a variation on the very powerful "Page Teasers" snippet by @o-l-e

With this very powerful snippet it is possible to pull-in <em>any</em> <code>key: value</code> from <em>any</em> <code>.txt/.yml</code> data file into <em>any</em> <code>template</code> within a site, effectively reusing  <em>any</em> content.

It is very handy for eliminating duplicate content files throughout a site.

Place a <code>key: value</code> pair into any <code>.yml</code> data file. For this example the <code>key: value</code> pair we want to re-use is <code>info: blurb</code> from <code>project_z.yml</code>.

For this example we will use the following directory structure.

    <content>
        <projects>
            <example_page>
                example_page.template_x.yml
                    duplicate_content: 
                        project_z: projects/special_projects/project_z
            <special_projects>
                <project_z>
                    project_z.yml
                        info: blurb
                special_projects.yml
            projects.yml
        _shared.yml

Place the following code in any <code>template</code>. For this example we will place this code in  <code>template_x.html</code>. The <code>{% if page.duplicate_content %}</code> statement is optional. The <code>{% block duplicate_content_project_z %}</code> statement is only needed if using more than one <code>teaser</code> on a page and could be named anything.

    {% if page.duplicate_content %}
    	{% block duplicate_content_project_z %}
    	    {% set page = get(page.duplicate_content.project_z) %}
	        <div>{{page.info}}</div>
    	{% endblock %}
    {% endif %}

When rendering the <code>example_page</code> in a browser with the link, <code>http://www.yoursite.com/example_page/</code>, the following <code>html</code> with be included in the page. This duplicate content is being re-used and is taken from <code>project_z</code>.

    <div>blurb</div>

<code>blurb</code> is defined in the <code>projects/special_projects/project_z/project_z.yml</code> file with the <code>key: value</code> pair <code>info: blurb</code>.

Looking at the directory structure above, it is important to note, the <code>example_page</code> will be rendered using the template <code>template_x.html</code> while <code>project_z</code> would be rendered using the template <code>project_z.html</code> or by <code>default.html</code> if <code>project_z.html</code> does not exist.

Also, within this example, we could have pulled-in <em>any</em>, and as many, <code>key: value</code>'s defined in the <code>project_z.yml</code> data file into <code>example_page</code> as we desired.



